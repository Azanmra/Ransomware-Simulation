<h1>Ransomware-Simulation</h1>
**WARNING THIS PROJECT IS ONLY FOR EDUCATIONAL PURPOSES, NOT FOR ANYONE TO COMMIT ANY SORT OF CYBERCRIME FROM THIS PROJECT**

<h2>Description</h2>

This is a brief simulation of how ransomware can affect a personal computer in real time. Ransomware is a type of malicious software that blocks access to a computer’s data by encrypting files and then demanding a ransom payment from the victim to restore access. However, even if the ransom is paid, there is no guarantee that the attacker will provide the decryption key. Ransomware is one of the most damaging types of cyberattacks, as it can lead to severe consequences such as data loss, business downtime, financial costs, and the exposure of sensitive information.

<br />


<h2>Requirements:</h2>

- Oracle VM Virtual Box
- Virutal Studio Code 2022 (C#)
- An assortment of files on the virutal machine for demonstration (Documents, pdf files, picture etc..)
- Windows Firewall and Windows Security


<h2>Objectives:</h2>

- Demonstrate ransomware behavior by stimulating file encryption on a users system
- Understand the impact of ransomware on data avaliability and system usability
- Practice file recovery technique using a provided decrypter tool
- Recognize security best practices to prevent ransomware infections in real-world environments
- Gain hands-on experience in a safe environment to better understand cyber defense measures


<h2>Configuring virutal machine and environment for ransomware simulation</h2>

- After the virtual machine is configured and running, ensure the ransomware files are stored on the local disk so the encrypter and decrypter can be accessed once specific files are encrypted.
- The encrypter program will be flagged by Windows Security and must be manually unblocked before execution.
- Virus and Threat Protection will detect the file as a trojan or malicious software, requiring user action to allow it to run.
- Windows Firewall may also block the ransomware when downloaded from the internet.
- Common delivery methods for ransomware include phishing emails, malicious attachments, and unsecured networks.

<a href='https://postimg.cc/LqT1XNXS' target='_blank'><img src='https://i.postimg.cc/pTNYsSMm/Capture.png' border='0' alt='Capture'/></a>

<a href='https://postimg.cc/dZ7k5F9Q' target='_blank'><img src='https://i.postimg.cc/x85vTTJm/Capture2.png' border='0' alt='Capture2'/></a>

<a href='https://postimg.cc/yW5SkJVD' target='_blank'><img src='https://i.postimg.cc/NfG8CTSk/Capture3.png' border='0' alt='Capture3'/></a>

<a href='https://postimg.cc/zLJy9Kkc' target='_blank'><img src='https://i.postimg.cc/QM7cKqKh/Capture5.png' border='0' alt='Capture5'/></a>


<h2>Encrypter simulation of the ransomware</h2>

- The C# ransomware code targets files located in Desktop, Documents, and Pictures, encrypting their contents.
- After encryption, a GUI appears, demanding a ransom to be paid in Bitcoin (BTC) and requiring the victim to send the transaction ID to a specified email address.
- The ransomware uses AES (Advanced Encryption Standard) with a 256-bit key length for both encryption and decryption.
- AES is a widely used symmetric encryption algorithm, selected by the U.S. government as the standard for securing sensitive data.

- Example files on the Desktop, such as Microsoft Edge shortcuts, log.txt, and images, will be encrypted when the executable containing the encrypter code is run.

- Once encrypted:
  - Files will no longer appear the same.
  - File names may change.
  - The content will be unreadable or unreachable by the system without the decryption key.


<a href='https://postimg.cc/f3L8Mtz8' target='_blank'><img src='https://i.postimg.cc/9fPKtZvH/Capture11.png' border='0' alt='Capture11'/></a>

<a href='https://postimg.cc/ThXHDPC3' target='_blank'><img src='https://i.postimg.cc/3ryMz4Gm/Capture6.png' border='0' alt='Capture6'/></a><br /><a href='https://postimages.org/'></a><br />

<img src="https://i.ibb.co/fVdN853f/Capture7.png" width="425"/> <img src="https://i.ibb.co/C5RVNg23/Capture9.png" width="425"/> 

<a href='https://postimg.cc/qhmh4q7x' target='_blank'><img src='https://i.postimg.cc/4yGzvhkq/Capture8.png' border='0' alt='Capture8'/></a>


<h2>Decryption simulation of the ransomware</h2>

- The provided code is used to decrypt the AES key, which was previously used to encrypt files during the ransomware attack.
- Running the decrypter executable should restore the encrypted files to their original state before the ransomware was deployed.
- In real-world cyberattacks, attackers may not honor ransom payments and may refuse to decrypt the victim’s files.
- If a ransomware attack occurs, immediately isolate the affected system from the network and attempt to restore files from a recent backup.
- If restoring from backup is not possible, the safest approach is to reimage the affected system and reconfigure the network to ensure it is secure and fully operational.

<a href='https://postimg.cc/S2QmrphX' target='_blank'><img src='https://i.postimg.cc/S2QmrphX/Capture15.png' border='0' alt='Capture15'/></a>

<a href='https://postimg.cc/JyxLtdkR' target='_blank'><img src='https://i.postimg.cc/JyxLtdkR/Capture13.png' border='0' alt='Capture13'/></a>

<a href='https://postimg.cc/XXm0Z5pB' target='_blank'><img src='https://i.postimg.cc/XXm0Z5pB/Capture14.png' border='0' alt='Capture14'/></a>


Before running any suspicious files, a good practice is to scan them using VirusTotal.com. Malware is constantly evolving, and sometimes system security software may not detect it. VirusTotal checks the file against multiple antivirus engines to determine if it is potentially safe to use.

<a href='https://postimg.cc/ZW9HW9vn' target='_blank'><img src='https://i.postimg.cc/ZW9HW9vn/Capture16.png' border='0' alt='Capture16'/></a>

<a href='https://postimg.cc/B8HCCdgG' target='_blank'><img src='https://i.postimg.cc/B8HCCdgG/Capture17.png' border='0' alt='Capture17'/></a>

