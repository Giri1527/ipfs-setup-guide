# 🚀 InterPlanetary File System (IPFS) Setup Guide

![IPFS Logo](https://ipfs.io/images/ipfs-logo.svg)

---

## **📖 What is IPFS?**

**IPFS (InterPlanetary File System)** is a **protocol** and **peer-to-peer network** for storing and sharing data in a **distributed file system**.

### **✨ Key Features**
- ✅ **Content-addressed storage** with a unique **CID** for each file  
- ✅ **Peer-to-peer file sharing** similar to BitTorrent  
- ✅ **Decentralized & resilient** storage network  
- ✅ Retrieve any file from **any node using its CID**  
- ✅ Uses a **Distributed Hash Table (DHT)** to locate files  

🔗 **Official Website:** [https://ipfs.io/](https://ipfs.io/)

---

## **1️⃣ Install IPFS (Kubo) on Linux**

Update and download the IPFS binary:

```bash
sudo apt update
wget https://dist.ipfs.tech/kubo/v0.29.0/kubo_v0.29.0_linux-amd64.tar.gz
```

Extract the package and install:

```bash
tar -xvzf kubo_v0.29.0_linux-amd64.tar.gz
cd kubo
sudo bash install.sh
```

Verify installation:

```bash
ipfs --version
```

---

## **2️⃣ Initialize IPFS Node**

```bash
ipfs init
```

- Creates a local IPFS repository  
- Generates **peer identity keys** for your node  

📸 *Example Output:*  
![ipfs-init-output](images/ipfs-init.jpg)

---

## **3️⃣ Start IPFS Daemon**

```bash
ipfs daemon
```

- Starts the IPFS node and connects to the network  
- Look for the **Web UI link** in the output  

**Web UI:** [http://127.0.0.1:5001/webui](http://127.0.0.1:5001/webui)

📸 *Daemon Running Example:*  
![ipfs-daemon-output](images/ipfs-daemon.jpg)

---

## **4️⃣ Upload & Fetch Files on IPFS**

### **Step 1: Create a Sample File**
```bash
echo "Hello IPFS" > demo.txt
```

### **Step 2: Add File to IPFS**
```bash
ipfs add demo.txt
```
Example output:
```
added QmXyz123456789... demo.txt
```

### **Step 3: Fetch File Using CID**
```bash
ipfs cat <your_file_hash>
```
Replace `<your_file_hash>` with the **CID** from the previous step.

📸 *File Fetch Example:*  
![ipfs-cat-output](images/ipfs-cat.jpg)

---

## **✅ Your File is Now in the Decentralized IPFS Network!**

- Share the **CID** with others to allow file access.  
- Files can also be accessed using any **public IPFS gateway**, e.g.:

```
https://ipfs.io/ipfs/<your_file_hash>
```

---

## **📌 Tips**
- Keep the **IPFS daemon running** to host your files.  
- Use **pinning services** if you want your files to stay on the network permanently.  
- Screenshots should be placed in the `images/` folder for the README to display them properly.

---
