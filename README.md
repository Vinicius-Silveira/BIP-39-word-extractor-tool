# BIP-39 Seed Phrase Extraction & Generation Tool

A lightweight, self-contained web utility designed to extract, validate, and generate BIP-39 compliant mnemonics directly in the browser. This tool is built with a focus on privacy and transparency, utilizing the official Bitcoin BIP-39 English wordlist.

## 🚀 Features

* **Extraction & Validation**: Paste any text to extract all words and instantly validate them against the official BIP-39 English wordlist (2048 words).
* **Checksum Verification**: Automatically identifies if a 12-word phrase has a mathematically valid BIP-39 checksum.
* **Two Generation Modes**:
    * **Standard BIP-39**: Generates a cryptographically secure 12-word mnemonic using the full 2048-word list.
    * **Custom Pool Generation**: Generates a valid 12-word mnemonic using *only* words from your provided text. It iteratively searches for a combination from your specific word pool that satisfies the BIP-39 checksum requirements.
* **Privacy First**: No server-side processing. All logic runs locally in your browser using the Web Crypto API.

## 🛠️ Technical Details

* **Wordlist**: Fetches the official `english.txt` directly from the [bitcoin/bips](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt) GitHub repository.
* **Cryptography**: Uses the Web Crypto API (`SHA-256`) for checksum calculations and secure entropy generation.
* **Architecture**: Single HTML file with embedded CSS and JavaScript for maximum portability.

## 📖 Usage

1.  **Extract**: Paste a list of words or a block of text into the input area. Click "Extract All Words & Validate".
2.  **Analyze**: View which words are part of the BIP-39 standard and which are not.
3.  **Generate**: 
    * Use the "Generate Full BIP-39" button for a standard wallet seed.
    * Use the "Generate from Extracted" button to create a valid seed phrase strictly using words you provided.

## ⚠️ Disclaimer

This tool is provided for **educational and testing purposes only**. 
* Always ensure you are using this tool in a secure, offline-capable environment if handling sensitive data. 
* Never share your 12-word mnemonic with anyone.
* The developer is not responsible for any loss of funds resulting from the use of this software.

---
*Developed with a focus on clean architecture and cryptographic sovereignty.*