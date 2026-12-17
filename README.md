# Matrix Morpheus GRUB Theme: Linux Mint Edition
**Red Pill vs Blue Pill**

A minimalist Matrix-inspired GRUB theme featuring full-screen dynamic backgrounds that change between Linux Mint, Windows, and Advanced Settings.

Forked from [Priyank-Adhav/Matrix-Morpheus-GRUB-Theme](https://github.com/Priyank-Adhav/Matrix-Morpheus-GRUB-Theme), with the Arch icon swapped for Linux Mint and an extra red icon set.

---

**Note:**  
Currently, the theme only includes the **Linux Mint**, **Windows** and **Advanced** icons.  
 
Also, while the icons are **arranged horizontally** on screen,  
you still navigate using the **Up** and **Down arrow keys** as in a normal GRUB menu.

---

![Matrix Morpheus GRUB Theme for Linux Mint, green and red icon sets](preview-mint.png)

## Icon sets

Two icon sets are included:

- **Green** (default): `Matrix/icons`
- **Red**: `extras/mint-red`

The preview above shows both.

## Installation

1. Clone the repo

```shell
git clone https://github.com/CSmith358/Matrix-Morpheus-GRUB-Theme-Linux-Mint
```

2. Go into the folder 

```shell
cd Matrix-Morpheus-GRUB-Theme-Linux-Mint
```

3. Make the installer executable

```shell
chmod +x install.sh
```

4. Execute the installation script as admin

Green icons (default):

```shell
sudo ./install.sh
```

Red icons:

```shell
sudo ./install.sh red
```

5. Reboot to test your new theme

---

## Optional: Simplify Your GRUB Menu

This theme is designed for a two entry layout, and doesn't visually handle additional entries.

If your GRUB menu currently has extra entries such as:

- “Advanced options for Linux Mint”
- “UEFI Firmware Settings”

I would recommend you remove the extra menu entries from the grub config if you don't use them.

---

## Credits

- Original theme by [Priyank-Adhav](https://github.com/Priyank-Adhav/Matrix-Morpheus-GRUB-Theme)
- Made with AI Assistance
