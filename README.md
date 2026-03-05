
# File Zipper using Huffman Encoding

## 📌 Project Overview

This project implements a **file compression and decompression system using the Huffman Encoding algorithm**.
It reduces file size by assigning **shorter binary codes to frequently occurring characters** and **longer codes to less frequent characters**.

The system demonstrates how **lossless data compression** works internally, similar to techniques used in ZIP utilities.

This project includes:

* Huffman Tree construction
* Frequency analysis of characters
* Binary encoding of data
* File compression and decompression
* A simple Node.js server to run the system

---

## ⚙️ Tech Stack

* **Node.js**
* **JavaScript**
* **Huffman Coding Algorithm**
* **File System (fs module)**

---

## 🧠 How Huffman Compression Works

1. Read the input file.
2. Count frequency of each character.
3. Build a **Huffman Tree** based on character frequencies.
4. Generate **binary codes** for each character.
5. Replace characters with their binary codes.
6. Save the compressed binary output.

During decompression:

1. The Huffman tree is reconstructed.
2. Binary codes are decoded back into the original characters.

This ensures **lossless compression**, meaning no data is lost.

---

## 📂 Project Structure

```
file-zipper
│
├── input/
│   └── input.txt
│
├── output/
│   ├── compressed.huff
│   └── decompressed.txt
│
├── public/
│   └── index.html
│
├── compress.js
├── decompress.js
├── huffman.js
├── server.js
├── package.json
```

---

## 🚀 How to Run the Project

### 1️⃣ Install dependencies

```bash
npm install
```

### 2️⃣ Start the server

```bash
node server.js
```

Server runs at:

```
http://localhost:3000
```

### 3️⃣ Compress a file

Place the file in the `input` folder and run the compression module.

### 4️⃣ Decompress a file

The system reconstructs the original file from the compressed format.

---

## 📊 Key Concepts Demonstrated

* Greedy Algorithms
* Tree Data Structures
* Priority Queues
* Data Compression Techniques
* File Handling in Node.js

---

## 🎯 Learning Outcomes

Through this project I learned:

* How **Huffman coding works internally**
* Implementation of **binary tree based compression**
* Handling files using **Node.js**
* Building algorithm-based real-world systems

---

## 🔮 Future Improvements

* Support for large file compression
* Binary-level compression for higher efficiency
* Drag-and-drop file upload interface
* Compression ratio visualization

---

## 👨‍💻 Author

**Parth Yadav**
