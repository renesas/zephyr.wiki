# MCUboot ML-DSA-87 post-quantum secure boot on EK-RA8P1

  Branch information: https://github.com/renesas/zephyr/tree/wip_ra

  Application: https://github.com/renesas/zephyr/tree/wip_ra/samples/sysbuild/with_mcuboot

  README: https://github.com/renesas/zephyr/blob/wip_ra/samples/sysbuild/with_mcuboot/README.rst

  Related modules (fetched automatically by `west update`):

  | Module | Branch | Information |
  | --- | --- | --- |
  | MCUboot | [v2.4.0-zephyr-pqc-port](https://github.com/renesas/mcuboot/tree/v2.4.0-zephyr-pqc-port) | ML-DSA-87 image verification in the bootloader and ML-DSA-87 signing in `imgtool` |
  | TF-PSA-Crypto | [v1.1.0-zephyr-pqc-port](https://github.com/renesas/tf-psa-crypto/tree/v1.1.0-zephyr-pqc-port) | ML-DSA-87 through the PSA Crypto API (`psa_verify_message()`) |
  | mldsa-native | [3fc19982](https://github.com/zephyrproject-rtos/mldsa-native/tree/3fc19982839305d305071f0de0c540bc9c9bea8a) | ML-DSA (FIPS 204) implementation used by TF-PSA-Crypto |
  | Mbed TLS | [554163f6](https://github.com/zephyrproject-rtos/mbedtls/tree/554163f6f7b2ec71fed9b423e81f2217a8615d29) | Upstream Zephyr Mbed TLS module (unchanged) |

  **About ML-DSA-87 in MCUboot:**
  * ML-DSA-87 (FIPS 204) is the NIST post-quantum digital signature standard, at NIST Security Category 5.
  * Public key: 2592 bytes. Signature: 4627 bytes.
  * Always runs in *Pure* mode: the signature covers the image directly (header + image + protected TLVs) with no pre-hash, so the image slot must be memory-mapped. On EK-RA8P1 the slots are
  in MRAM.
  * MCUboot verifies the signature with the PSA Crypto API (TF-PSA-Crypto + mldsa-native).

  **Hardware requirement:**
  * Connect USB cable → J10 (J-Link OB) for flashing and USB UART
  * Keep the J-Link OB jumpers in their default configuration (see the EK-RA8P1 User's Manual)

  <!-- Add board picture here -->


  ## Sample setup:
  1. Setting up Zephyr repository:

     a. If you haven't set up the Zephyr development environment yet, follow the guide at [Getting Started Guide — Zephyr Project 
  Documentation](https://docs.zephyrproject.org/latest/develop/getting_started/index.html).

     b. Add the Renesas GitHub repository as a remote and check out the [wip_ra](https://github.com/renesas/zephyr/tree/wip_ra) branch:
     ```bash
     $ cd <path to your zephyrproject>/zephyr/
     $ git remote add renesas_github https://github.com/renesas/zephyr.git
     $ git fetch renesas_github wip_ra
     $ git checkout -b wip_ra renesas_github/wip_ra
     ```

     c. Update MCUboot, TF-PSA-Crypto, mldsa-native, Mbed TLS and hal_renesas revisions:
     ```bash
     $ west update mcuboot tf-psa-crypto mldsa-native mbedtls hal_renesas
     ```

     d. Install the MCUboot `imgtool` Python requirements. `dilithium-py` is needed to sign images with ML-DSA-87:
     ```bash
     $ pip install -r <path to your zephyrproject>/bootloader/mcuboot/scripts/requirements.txt
     ```

     e. Source the Zephyr build environment, at "<Path to your>/zephyrproject/zephyr":
     ```bash
     $ cd <path to your zephyrproject>/zephyr/
     $ source zephyr-env.sh
     ```

  2. Build the sample application:

  Use `west build` with sysbuild to compile MCUboot and the application, with ML-DSA-87 selected as the signature type:
  ```bash
  $ west build -b ek_ra8p1/r7ka8p1kflcac/cm85 --sysbuild -p always samples/sysbuild/with_mcuboot/ -- -DSB_CONFIG_BOOT_SIGNATURE_TYPE_ML_DSA=y
  ```

  Sysbuild then:
  * Builds MCUboot with `CONFIG_BOOT_SIGNATURE_TYPE_ML_DSA=y`, with the ML-DSA-87 public key built in.
  * Builds the application and signs it with `imgtool`, using the default demo key `bootloader/mcuboot/root-mldsa-87.pem`.

  Build output:
  | Image | Output | Size |
  | --- | --- | --- |
  | MCUboot | `build/mcuboot/zephyr/zephyr.hex` | ~46 KB / 64 KB boot partition |
  | Application (signed) | `build/with_mcuboot/zephyr/zephyr.signed.hex` | ~29 KB / 344 KB slot |

  Optional: to enable ML-DSA-87 without passing it on the command line every time, add this line to `samples/sysbuild/with_mcuboot/sysbuild.conf`:
  ```
  SB_CONFIG_BOOT_SIGNATURE_TYPE_ML_DSA=y
  ```

  3. Flash the application:
  Flashing is as simple as building. After the build, run in the console:
  ```bash
  $ west flash
  ```
  This flashes both MCUboot and the signed application.

  4. Expected result:

  Open a serial terminal (115200 8N1) on the J-Link OB virtual COM port. MCUboot verifies the ML-DSA-87 signature of the application and then boots it:
  ```
  *** Booting MCUboot v2.4.0-44-g1033fb9c ***
  *** Using Zephyr OS build ... ***
  *** Booting Zephyr OS build ... ***
  Address of sample 0x2010000
  Hello sysbuild with mcuboot! ek_ra8p1
  ```

  <!-- Add console log screenshot here -->

  If the signature check fails (for example, an image signed with a different key), MCUboot refuses to boot the image and the application banner never appears.


  ## Appendix
  How to use your own ML-DSA-87 signing key:

  `root-mldsa-87.pem` is a public demo key for development only. Do **not** use it in production.

  1. Generate a new ML-DSA-87 private key with `imgtool`:
  ```bash
  $ cd <path to your zephyrproject>/bootloader/mcuboot/scripts/
  $ python3 imgtool.py keygen -k <path to your key>/my-mldsa-87.pem -t mldsa-87
  ```

  2. Build with the new key. Sysbuild passes it to both MCUboot (which embeds the public key) and the application signing step:
  ```bash
  $ west build -b ek_ra8p1/r7ka8p1kflcac/cm85 --sysbuild -p always samples/sysbuild/with_mcuboot/ -- -DSB_CONFIG_BOOT_SIGNATURE_TYPE_ML_DSA=y -DSB_CONFIG_BOOT_SIGNATURE_KEY_FILE=\"<path to
  your key>/my-mldsa-87.pem\"
  ```

  3. Check the signature TLVs in the signed image:
  ```bash
  $ python3 imgtool.py dumpinfo <path to your build>/with_mcuboot/zephyr/zephyr.signed.bin
  ```
  ```
  The TLV area should contain `SIG_PURE (0x28)`, `KEYHASH (0x1)` and `MLDSA87 (0x27)` with length `0x1213` (4627 bytes).

  Checked by building:
  - The command in step 2 builds cleanly.
  - MCUboot uses 46,256 B of its 64 KB partition. The app uses 28,940 B of its slot.
  - The app links at 0x2010000.
  - imgtool dumpinfo shows SIG_PURE plus an MLDSA87 TLV of 4627 bytes, as written in the appendix.