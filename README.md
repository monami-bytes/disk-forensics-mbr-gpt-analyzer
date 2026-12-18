<h1 align="center">MBR vs GPT – Disk Partition Table Detector</h1>

<p align="center">
  A Python-based command-line utility for identifying disk partitioning schemes and extracting partition information.
</p>

<p align="center">
  <b>Digital Forensics | Disk Forensics | Python</b>
</p>

---

<h2>1. Project Overview</h2>

<p>
The Partition Table Detector was developed during my Digital Forensics internship at the National Cyber Forensics Laboratory (NCFL), Delhi Police.
</p>

<p>
The tool identifies the partitioning scheme used by physical storage devices (MBR or GPT) and extracts relevant partition-level information through raw disk analysis.
</p>

<p>
Two versions were developed: one for Linux and another for Windows. The Windows version was designed to function on Linux as well through platform-specific conditional handling.
</p>

<h2>2. Key Features</h2>

<ul>
  <li>Physical drive detection (internal and external).</li>
  <li>MBR and GPT partition scheme identification.</li>
  <li>Partition information extraction.</li>
  <li>Starting and ending sector identification.</li>
  <li>Partition size calculation.</li>
  <li>Filesystem type identification.</li>
  <li>Bootable and non-bootable status detection.</li>
  <li>Interactive command-line interface.</li>
  <li>Selective partition-level inspection.</li>
</ul>

<h2>3. Technical Implementation</h2>

<h3>MBR Analysis</h3>

<p>
The tool examines Sector 0 to identify the Master Boot Record and interpret its partition table.
</p>

<ul>
  <li>MBR signature validation (0x55AA).</li>
  <li>Partition entry extraction.</li>
  <li>Partition type identification.</li>
  <li>Starting sector and sector count extraction.</li>
  <li>End-sector calculation.</li>
  <li>Bootable flag identification (0x80).</li>
</ul>

<p><b>End-sector calculation:</b></p>

<pre>End Sector = (Start Sector + Sector Count) - 1</pre>

<h3>GPT Analysis</h3>

<p>
For GPT-based disks, the tool examines Sector 1 to identify and interpret the GPT header.
</p>

<ul>
  <li>GPT signature identification (EFI PART).</li>
  <li>CRC32 checksum validation.</li>
  <li>Partition entry array location retrieval using LBA.</li>
  <li>Partition start and end LBA extraction.</li>
  <li>Partition type GUID identification.</li>
  <li>Bootability inference using partition type GUIDs and attribute bits.</li>
</ul>

<h3>Filesystem Detection</h3>

<ul>
  <li><b>MBR:</b> Filesystem identification using the partition type byte.</li>
  <li><b>GPT:</b> Filesystem identification using the 16-byte partition type GUID.</li>
</ul>

<h2>4. Interactive Analysis Options</h2>

<p>The command-line interface provides three primary analysis options:</p>

<ol>
  <li>View all analysis results.</li>
  <li>Choose a physical device for inspection.</li>
  <li>View information about a specific partition.</li>
</ol>

<p>Selective partition inspection includes partition details, size, starting sector, ending sector, filesystem type and bootable status.</p>

<h2>5. Technologies and Libraries</h2>

<table>
  <thead>
    <tr>
      <th>Technology</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Python 3</td><td>Core implementation</td></tr>
    <tr><td>os</td><td>Operating system and file operations</td></tr>
    <tr><td>sys</td><td>Platform-specific information</td></tr>
    <tr><td>struct</td><td>Raw binary data parsing</td></tr>
    <tr><td>zlib</td><td>CRC32 checksum validation</td></tr>
    <tr><td>pathlib</td><td>File path handling</td></tr>
    <tr><td>re</td><td>Physical disk name identification</td></tr>
    <tr><td>HxD</td><td>Hexadecimal examination</td></tr>
    <tr><td>FTK</td><td>Forensic examination and cross-checking</td></tr>
  </tbody>
</table>

<p>
The implementation uses Python standard-library modules and does not require external pip installations.
</p>

<h2>6. Screenshots and Demonstrations</h2>

<h3>Tool Overview</h3>

<p>Physical drive detection and interactive analysis menu.</p>

<p align="center">
  <img src="screenshots/01-tool-overview.png" alt="Tool Overview" width="90%">
</p>

<h3>MBR Partition Analysis</h3>

<p>Demonstration of MBR partition information extraction.</p>

<p align="center">
  <img src="screenshots/02-mbr-analysis.png" alt="MBR Analysis" width="90%">
</p>

<h3>GPT Partition Analysis</h3>

<p>Demonstration of GPT header and partition entry analysis.</p>

<p align="center">
  <img src="screenshots/03-gpt-analysis.png" alt="GPT Analysis" width="90%">
</p>

<h3>Selective Partition Analysis</h3>

<p>Device selection and individual partition inspection.</p>

<p align="center">
  <img src="screenshots/04-selective-analysis.png" alt="Selective Analysis" width="90%">
</p>

<h2>7. System Requirements</h2>

<ul>
  <li>Python 3 installed.</li>
  <li>Administrator privileges on Windows or root privileges on Linux.</li>
  <li>Access to physical storage devices.</li>
</ul>

<h2>8. Learning Outcomes</h2>

<ul>
  <li>Understanding MBR and GPT partitioning architectures.</li>
  <li>Working with raw disk structures and hexadecimal data.</li>
  <li>Understanding sector-based partition boundary calculations.</li>
  <li>Filesystem identification and partition analysis.</li>
  <li>CRC32 checksum validation.</li>
  <li>Python-based command-line tool development.</li>
  <li>Cross-platform storage access considerations.</li>
</ul>

<h2>9. Confidentiality Statement</h2>

<p>
This repository serves as a professional portfolio overview of my internship project and technical learning.
</p>

<p>
The original source code, internal datasets, forensic evidence and confidential institutional information are not publicly shared.
</p>

<p>
This is an independently maintained portfolio documentation and is not an official software release or endorsement by NCFL or Delhi Police.
</p>

<h2>10. Acknowledgement</h2>

<p>
I would like to acknowledge the National Cyber Forensics Laboratory (NCFL), Delhi Police, for the internship opportunity and practical exposure to digital forensic examination, particularly in disk forensics.
</p>

<p>
  <b>Note:</b> Due to confidentiality considerations associated with the internship, the complete source code has not been made publicly available. This repository provides an overview of the project's functionality, technical implementation, and selected demonstrations.
</p>

---

<p align="center">
  <b>Project Domain:</b> Digital Forensics | Disk Forensics<br>
  <b>Programming Language:</b> Python<br>
  <b>Project:</b> MBR vs GPT Partition Table Detector
</p>
