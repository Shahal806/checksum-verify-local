# Local SHA-256 Checker

**Live app:** https://shahal806.github.io/checksum-verify-local/ — runs in your browser, nothing is uploaded.

Compare a downloaded file with the SHA-256 fingerprint the publisher provides. Open `index.html` in a modern browser, choose a file up to 64 MiB, paste the expected 64-character hash, and press Enter or select **Check file**.

For a quick test, choose an empty file. Its expected SHA-256 is `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855`. Change the last digit to see the mismatch result.

A match confirms the bytes match the expected fingerprint. It does not establish that the source itself is trustworthy. No file or hash is uploaded.

If your browser does not allow Web Crypto for local files, run `python -m http.server 8000 --bind 127.0.0.1` in this directory and open <http://localhost:8000>. For larger files, use your operating system’s tool, such as `Get-FileHash -Algorithm SHA256 .\file.zip` on Windows.
