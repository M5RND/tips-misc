
# Fix for 'FATAL ERROR' running (Electron based) AppImage

ISSUE: `FATAL`, `The SUID sandbox helper binary was found, but is not configured correctly.`

---

**Summary**: For a local tool, using **`--no-sandbox`** is
             the most practical and widely accepted solution.

---

This error occurs because app is built on **Electron**, which requires a 
specific security sandbox configuration that fails inside the temporary mount 
created by AppImage on modern Linux kernels. The application aborts because 
it cannot verify the `chrome-sandbox` binary has the correct root ownership
and SUID bit (`4755`) inside the read-only mount.

Here are the three ways to fix it, ordered from easiest to most secure:

### 1. The Quick Fix: Disable Sandbox (Recommended for Testing)
Since Runbooks is a local developer tool, you can safely bypass the sandbox 
check by adding the `--no-sandbox` flag. This is the standard workaround for
Electron AppImages on restrictive systems.

```bash
./SomeApp-0.1-xxx.AppImage --no-sandbox
```

To make this permanent without typing the flag every time, you can create 
a simple alias in your `~/.bashrc` or `~/.zshrc`:

```bash
alias runbooks='./Runbooks-0.20.1-linux-x86_64.AppImage --no-sandbox'
```

### 2. The Permanent Fix: Enable Unprivileged User Namespaces
If you prefer not to disable the sandbox, you can allow your kernel to let 
unprivileged users create namespaces (which Electron needs). This is often
disabled by default on Ubuntu 24.04+ and Debian.

**Temporary (until reboot):**
```bash
sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0
# OR for some distros:
sudo sysctl -w kernel.unprivileged_userns_clone=1
```

**Permanent:**
Create a config file to persist the setting:
```bash
echo "kernel.apparmor_restrict_unprivileged_userns=0" | sudo tee /etc/sysctl.d/60-electron-appimages.conf
```
*Note: This lowers security slightly for all applications.*

### 3. The "Secure" Fix: Extract and Set Permissions
If you must keep the sandbox enabled and system restrictions tight, you must
extract the AppImage, manually set the SUID bit on the sandbox binary, and 
run the internal executable.

```bash
# 1. Extract the AppImage
./SomeApp-0.1-xxx.AppImage --appimage-extract

# 2. Enter the directory
cd squashfs-root

# 3. Fix ownership and permissions (Requires Root)
sudo chown root:root chrome-sandbox
sudo chmod 4755 chrome-sandbox

# 4. Run the internal launcher
./AppRun
```

