# Job Control

Job Control ডেস্কটপ অ্যাপের installer আর update এই repo-র [Releases](https://github.com/mohammed-emdad-hosain/job-control-releases/releases/latest) পাতায় পাওয়া যায়। অ্যাপের source code এখানে নেই।

## ডাউনলোড

Releases পাতার সবচেয়ে নতুন release থেকে নিজের কম্পিউটারের ফাইলটি নিন:

- **Windows:** নামের শেষে `x64-setup.exe` আছে এমন ফাইল
- **macOS** (Intel ও Apple Silicon): `.dmg`
- **Linux:** `.AppImage`

নতুন version এলে অ্যাপ নিজেই জানায়। প্রতিটি update sign করা থাকে। অ্যাপ signature মিলিয়ে দেখে, তারপরই update নেয়।

## লাইসেন্স

Job Control লাইসেন্স-ভিত্তিক অ্যাপ। প্রথম ১৪ দিন ট্রায়াল চলে। ট্রায়াল শেষে লাইসেন্স না থাকলে অ্যাপ read-only হয়ে যায়।

## ডাউনলোড ঠিক আছে কিনা দেখা

প্রতিটি release-এ `SHA256SUMS.txt` থাকে। ডাউনলোড করা ফাইলের SHA-256 মান সেই তালিকার মানের সাথে মিলিয়ে নিন।

Windows (PowerShell):

```powershell
Get-FileHash .\ফাইলের-নাম -Algorithm SHA256
```

macOS:

```sh
shasum -a 256 ফাইলের-নাম
```

Linux:

```sh
sha256sum ফাইলের-নাম
```
