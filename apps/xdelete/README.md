# xDelete — BMW MGU (iDrive 7/8)

Standalone MGU Store app: switches the car to **rear-wheel drive** (xDrive off) through the DSC's own
`LMV_FUNKTION` diagnostic job, stopped in Park. Built from `cauliflowermossgrape/idrive7-apps`' proven
xDrive code, repackaged as its own app with its own screen and icon.

- **Modified for DSC_G20 `0F2510`** (G20 330i xDrive): the OFF write is attempted with the **engine
  running** (idle, P, parking brake, stationary) so you don't have to shut the car off. This is
  **unverified** on 0F2510 — the DSC may answer an NRC (often security-access NRC 33) and do nothing,
  which is safe.
- **Stationary + Selector-in-P + a two-press confirm are enforced. It will not switch while moving.**
- Reverts to AWD on the next ignition cycle unless the DSC accepts the on-write (then the "Restore AWD"
  button brings it back without a cycle).

Experimental. Use on a closed course. Not affiliated with xAutomotive's xDelete product.
