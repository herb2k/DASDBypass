# AppleKeyStore-Tahoe `notifyfix`

*T1 (no-SEP) Tahoe password-unlock notification patch*

## Summary

`notifyfix` forces the `esi` argument to `0` at both call sites into `notify_change_device_state` (offsets `0x9892` and `0x13e80`) inside `AppleKeyStore-Tahoe.kext`. The effect: the kext always broadcasts the device keybag’s lock-state notification as *unlocked*, regardless of its actual state.

This fixes every consumer that trusts the pushed notification instead of querying live state — Apple ID sign-in (no more double password prompt), SMS Forwarding, and iCloud Photos sync all resume working. It does **not** fix consumers that verify real state directly (Notification Center widgets, Keychain Access’s “Use Password” fallback) — those stay broken by design, because the underlying keybag genuinely has no valid unlock credential on a no-SEP machine.

## Background

Machine: MacBookPro14,3 (2017 15"), T1 security chip, **no SEP** — running macOS Tahoe via OCLP/BridgePatcher.

Symptom: Notification Center widgets show stale/placeholder content after any sleep + password-only unlock (Touch ID unlock is fine). Separately, Apple ID sign-in double-prompts for a password, and SMS Forwarding / iCloud Photos sync silently stop working after the same kind of wake.

Root cause (confirmed via DTrace on `loginwindow`/`opendirectoryd`/`coreauthd`): on a no-SEP Mac, a typed password cannot be turned into an ACM (Apple Credential Manager) credential at runtime — that conversion normally happens in the Secure Enclave. So a password-only wake calls the device keybag unlock (selector `0x09`) with *no* credential, `_unlock_keybag` genuinely fails, and the keybag’s lock-state flag stays set to locked. Touch ID works because it produces a real ACM credential via a different path.

Consumers of that lock state split into two groups:

- **State-verifying consumers** — widgets, Keychain Access’s “Use Password” fallback — query the real flag. Nothing short of an actual successful unlock satisfies them.
- **Notification-trusting consumers** — Apple ID sign-in, SMS Forwarding, iCloud Photos — read the *pushed* notification from `notify_change_device_state`, which only fires (correctly) on a real state transition. Since the state never legitimately transitions back to unlocked on a no-SEP password wake, these get stuck.

Several patches aimed at the first group were tried and confirmed **not** to work, because they tried to force the real unlock or its reported state to succeed without ever producing a valid credential: `unlockfix` (forced `_unlock_keybag`’s success flag), `statefix`/`encfix` (forced the reported lock-state fields to 0 in `_get_device_state_internal`/`_encode_extended_state`), and `pushfix` (forced the system-keybag update-port push to 0). All loaded and ran, none changed observed behavior — `aks_unlock_device` kept returning `0xe00002ce` and widgets stayed grey. This is expected: with FileVault off on this machine, the “lock” is a pure software policy flag, so none of this carries encrypted-data risk, but it also means there’s no legitimate way to flip it without a real credential.

`notifyfix` targets the second group instead, at the point where state gets *broadcast*, not where it’s verified.

## The patch

**Target:** `AppleKeyStore-Tahoe.kext/Contents/MacOS/AppleKeyStore`\
**Function:** `notify_change_device_state`\
**Call sites patched:** `0x9892`, `0x13e80`

At each call site, whatever instruction loads the real lock-state value into `esi` immediately before the `call notify_change_device_state` is replaced with a 2-byte `xor esi, esi` plus NOP padding to preserve the original instruction length, so no other offsets in the function shift:

```diff
--- a/AppleKeyStore (call site 1, offset 0x9892)
+++ b/AppleKeyStore (call site 1, offset 0x9892)
@@ load real lock-state arg, then call notify_change_device_state @@
-    <original: load real state into esi>
+    31 f6                      xor esi, esi
+    90 90 ...                  nop (pad to original length)
     e8 xx xx xx xx             call notify_change_device_state

--- a/AppleKeyStore (call site 2, offset 0x13e80)
+++ b/AppleKeyStore (call site 2, offset 0x13e80)
@@ second call site, same function @@
-    <original: load real state into esi>
+    31 f6                      xor esi, esi
+    90 90 ...                  nop (pad to original length)
     e8 xx xx xx xx             call notify_change_device_state
```

**Note for whoever applies this:** the exact original bytes/instruction being replaced at each site (register source, addressing mode, instruction length) should be pulled directly from a disassembly of the specific kext build you’re patching — they depend on the compiler’s codegen for that build and will shift between `AppleKeyStore-Tahoe` versions (e.g. 1.2.0 vs 1.3.0). The two offsets above and the `xor esi, esi` replacement are the confirmed, tested fix; treat this diff as the patch’s shape, not a literal byte-for-byte blob to copy without re-checking against your target binary.

## Results and scope

| Consumer | Before `notifyfix` | After `notifyfix` |
| --- | --- | --- |
| Apple ID sign-in prompt | Double password prompt | Fixed — single prompt |
| SMS Forwarding | Stops working after sleep/wake | Fixed |
| iCloud Photos sync | Stalls after sleep/wake | Fixed |
| Notification Center widgets | Grey/placeholder after password wake | **Not fixed** — by design |
| Keychain Access “Use Password” fallback | Fails silently | **Not fixed** — by design |

The widget and Keychain cases need a real keybag unlock, which this no-SEP hardware cannot produce from a password alone. Known workarounds for those: Touch ID unlock, `sudo pmset -a hibernatemode 25` (forces the FileVault-unwrap path on every sleep, which does produce a valid unlock), or a long Lock Screen “require password after sleep” grace period as a zero-patch fallback.

**Relation to other work in this area:** this is separate from the `effective_bag_handle_actual` Class C selector/handle fix (credited upstream in BridgePatcher PR #963 and later adopted verbatim into mainline OCLP, commit `f937492`, “thanks herb2k!”). That fix addresses a different bug (Class C handle rejection) and is unrelated to the sleep/wake notification problem `notifyfix` targets. `notifyfix` has not yet been proposed upstream to either project.
