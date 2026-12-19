* Disable Secure Boot in UEFI-BIOS
* Install CachyOS with encrypted root partition
  * I used it with Limine as bootloader, which means unencrypted /boot
* Follow https://wiki.cachyos.org/en/configuration/secure_boot_setup/ to enable secure boot
  * For MSI
    * Press delete (ENTF in German) during startup to enter BIOS
    * In BIOS press right shift + right ctrl (respectively "copilot") + alt + F2 to enable extended secure boot options
* To enable auto-unlock, run
`sudo systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=0+7 /dev/nvmeXn1pY<your-root-drive>`
  * Thanks [Spooky](https://discuss.cachyos.org/t/is-limine-able-to-work-with-tpm2-for-auto-unlock/11418/7) for finding out