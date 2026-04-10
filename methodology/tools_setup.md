# Tools Setup Guide (Kali Linux)

## Prerequisites
- Kali Linux (any recent version)
- Internet connection for package installation

## Step 1: Install JADX

```bash
sudo apt update
sudo apt install jadx -y
jadx --version  # verify installation
```

## Step 2: Verify apktool

```bash
apktool --version  # usually pre-installed on Kali
# If missing:
sudo apt install apktool -y
```

## Step 3: Download Target APK

```bash
mkdir -p ~/Desktop/re-project
cd ~/Desktop/re-project
git clone https://github.com/0xArab/diva-apk-file.git /tmp/diva-apk
cp /tmp/diva-apk/*.apk ./diva-beta.apk

# Verify:
ls -lh diva-beta.apk   # should be ~1.5MB
file diva-beta.apk      # should say "Android package (APK)"
```

## Step 4: Decompile

```bash
jadx -d diva-decompiled diva-beta.apk
ls diva-decompiled/sources/jakhar/aseem/diva/  # should show .java files
```

## Step 5: Extract Strings

```bash
strings diva-beta.apk > extracted_strings.txt
wc -l extracted_strings.txt  # should show ~17,000 lines
```

## Step 6: Read Manifest

```bash
cat diva-decompiled/resources/AndroidManifest.xml
```

## Tools Summary

| Tool | What It Does | Pre-installed on Kali? |
|------|-------------|----------------------|
| JADX | Decompiles APK → Java source code | No (apt install) |
| apktool | Decodes resources and manifest | Yes |
| strings | Extracts printable text from binaries | Yes |
| grep | Searches text patterns across files | Yes |
| file | Identifies file types | Yes |
