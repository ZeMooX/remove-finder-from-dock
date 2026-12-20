# Remove / Hide macOS finder from Dock

This repository intends to give a somewhat comprehensive guide, how the the Finder can be unpinned / removed from the Dock on recent versions of macOS.

The primary reason for doing so, is the lack of up to date and complete documentation on how this can be achieved and Apple making it evermore harder to modify the Dock / Finder behavior without providing any built-in solution.

> I strongly advise you to read this entire document carefully, especially if you have no or little prior experience in tampering with system files. Because that's what it ultimately is and thereby brings it's risks.

![](https://raw.githubusercontent.com/ZeMooX/remove-finder-from-dock/main/md-img/dock.png)

## Why?

You might be using a 3rd party file browser, don't want to waste valuable screen space, or simply don't need it.

Also it can't be asked too much to simply remove an icon from the Dock, is it?

## Caveats

Due to macOS relying quiet heavily on Finder for some core system functionality and having to disable several security mechanisms there are some caveats:

- **No** disk encryption (FileVault)

- **No** System Integrity Protection (SIP)

- macOS 11 and later use a [signed system volume (SSV)](https://support.apple.com/guide/security/signed-system-volume-security-secd698747c9/web). Modifying the system volume can prevent the Mac from booting. Do not use this guide on a Mac where you rely on those protections.

- Updating macOS re-enables Finder

- Desktop Icons aren't displayed (can be substituted with a 3rd party app)

- Only the Monterey setup below was tested by the maintainer. Later versions are community reports, not a compatibility guarantee.

## Tested Platform

Apple MacBook Pro 13 – Late 2020 (13.30 ", M1, 16 GB, 512 GB) - macOS Monterey

Community reports: [Sequoia 15.1.1](https://github.com/ZeMooX/remove-finder-from-dock/issues/1), [Sequoia 15.4](https://github.com/ZeMooX/remove-finder-from-dock/pull/2), and [Tahoe 26.5](https://github.com/ZeMooX/remove-finder-from-dock/issues/1#issuecomment-4458545796). [A Sequoia 15.6 user reported a mount failure](https://github.com/ZeMooX/remove-finder-from-dock/issues/3).

![](https://raw.githubusercontent.com/ZeMooX/remove-finder-from-dock/main/md-img/about.png)

## How

Having read all the previous points *meticulously* and still want to get rid of the Finder icon? Let's get started then.

### 1) Disable Security Mechanisms

1. Disable FileVault in the System Preferences -> Security & Privacy -> FileVault

2. Boot into recovery mode:
   
   - Apple Silicon: Turn off the system completely. Press & hold the power button until "Loading startup options" appears.
   
   - Intel: Restart your Mac and immediately hold down Command + R until you see the Apple logo.

3. Should you get prompted to login, do so with your administrator account.

4. Launch the Terminal from the menu ribbon with Utilities -> Terminal

5. Execute the following command(s):
   
   ```bash
   csrutil disable
   ```
   
   The following command only on Monterey and newer:
   
   ```bash
   csrutil authenticated-root disable
   ```

6. Reboot back into standard mode

### 2) Mount the System Partition

1. Launch the terminal application of your choice.

2. Create an empty mount point in your home directory. If this fails because the path exists, do not reuse it unless it is an empty directory, not a symlink, and not an existing mount point.

   ```bash
   mkdir -m 700 "$HOME/systemmount"
   ```

3. Identify the APFS volume with the `System` role for the macOS installation you intend to modify. Use `diskutil info /` to identify what the current root is mounted from, and `diskutil apfs list` to find the parent System volume. The running root may be a snapshot (for example, `disk3s1s1` of `disk3s1`). Do not use the snapshot, the Data volume, or an identifier copied from someone else.

4. Mount the **System volume**, substituting its actual identifier for the example `disk3s1`.

   ```bash
   sudo mount -o nobrowse -t apfs /dev/disk3s1 "$HOME/systemmount"
   ```

5. Before editing anything, use `mount` to verify that the intended System volume is mounted at `$HOME/systemmount` and that the mount is not read-only. The running root snapshot at `/` is not that separate mount.

#### If mounting says `Resource busy`

The cause of [the Sequoia 15.6 report](https://github.com/ZeMooX/remove-finder-from-dock/issues/3) was not established. Before trying again, check the device identifier and whether the System volume or target directory is already mounted:

```bash
diskutil info /
diskutil apfs list
mount
```

If the intended volume is already mounted at your intended path, verify its identity and write status rather than mounting it a second time. If it is mounted elsewhere, the target is in use, or you cannot confidently identify the System volume, stop. Do not force-unmount the active system, try random disk identifiers, or proceed to the plist edit after a failed mount.

### 3) Modify Plist File

Keep a backup copy of the original plist outside the mounted System volume before editing. Use the following path for your version:

Historical location mentioned by this guide on older macOS versions (not tested here):
```bash
~/systemmount/Library/Preferences/com.apple.finder.plist
```

Monterey and later:
```bash
~/systemmount/System/Library/CoreServices/Dock.app/Contents/Resources/DockMenus.plist
```
<sub>Thanks to [@journey-ad](https://github.com/journey-ad) for the Sequoia report and [@purpose-pending](https://github.com/purpose-pending) for the [path correction](https://github.com/ZeMooX/remove-finder-from-dock/pull/2).</sub>


Look for the `finder-running` key and add the following entry inside its array, unless the entry already exists:

```xml
<dict>
    <key>command</key>
    <integer>1004</integer>
    <key>name</key>
    <string>REMOVE_FROM_DOCK</string>
</dict>
```

On versions that use `DockMenus.plist`, verify the saved plist before proceeding. If `plutil` reports an error, stop and restore a known-good copy before attempting to create a boot snapshot.

```bash
plutil -lint "$HOME/systemmount/System/Library/CoreServices/Dock.app/Contents/Resources/DockMenus.plist"
```

**Optional, community-reported:** [@isqqcle](https://github.com/ZeMooX/remove-finder-from-dock/issues/1#issuecomment-4458545796) also added the same entry to the separate `trash` array on Tahoe 26.5. That optional change targets Trash, not Finder. The resulting Dock behavior was not independently tested.

### 4) Bless the modified system

Use the mount point of the verified System volume. The local `bless --help` describes `--mount` as taking a mount point, not a subdirectory. For the APFS snapshot workflow, the documented syntax is:

```bash
sudo bless --mount "$HOME/systemmount" --setBoot --create-snapshot
```

This invocation was not live-tested for the current guide update. Earlier [Sequoia feedback](https://github.com/ZeMooX/remove-finder-from-dock/issues/1) reported success with the absolute `CoreServices` path. If your installed `bless` does not support these flags or reports an error, stop rather than guessing a different path or rebooting into an unverified snapshot.

### 5) Reboot

Only after the snapshot command succeeds, reboot. Then right-click Finder and choose **Options → Remove from Dock**.

If an open-app dot lingers where Finder used to be, a [Tahoe 26.5 user](https://github.com/ZeMooX/remove-finder-from-dock/issues/1#issuecomment-4458545796) reported that turning off **Show indicators for open applications** in **System Settings → Desktop & Dock**, removing Finder, then turning the setting back on cleared it. This workaround changes an ordinary Dock preference; it does not require remounting the system.

## Sources / Credits

- [python - Can I mount the root (system) filesystem as writable in macOS Monterey? - Stack Overflow](https://stackoverflow.com/questions/73048614/can-i-mount-the-root-system-filesystem-as-writable-in-macos-monterey)

- [mac - MacOS 12.3.1 bless folder as bootable snapshot - Super User](https://superuser.com/questions/1715785/macos-12-3-1-bless-folder-as-bootable-snapshot)

- [Feedback by @journey-ad](https://github.com/ZeMooX/remove-finder-from-dock/issues/1)
