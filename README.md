# 🔎 Nmap Recon Project

This project contains reconnaissance scans performed using **Nmap** on a vulnerable machine (**Metasploitable**).  
It is part of my practical cybersecurity learning and documentation.

---

## 📂 Project Contents
- `README.md` → Project documentation  
- Multiple PNG scan outputs (Scan1, Scan2, Scan3, Scan4 series)

---

## 🛠️ Scans Performed

### 1. Basic TCP Scan
```bash
nmap <target-ip>
```
📌 Identifies open TCP ports.

![Scan1](Scan1.png)

---

### 2. Service Version Detection
```bash
nmap -sV <target-ip>
```
📌 Reveals running services & versions.

![Scan2](scan2.png)

---

### 3. vulnerability detection
```bash
nmap <target-ip> --script vuln
```
📌 Detects the target's operating system.

**Examples:**

![Scan3A](scan3(A).png)  
![Scan3B](scan3(B).png)  
![Scan3C](scan3(c).png)  
![Scan3D](scan3(D).png)

---

### 4. Aggressive Scan (Comprehensive Recon)
```bash
nmap -A <target-ip>
```
📌 Includes:
- OS Detection  
- Version Detection  
- Script Scans  
- Traceroute  

**Results (Multiple Variations):**

| Screenshot | Description |
|------------|-------------|
| ![Scan4A](scan4(A).png) | Aggressive scan result A |
| ![Scan4B](scan4(B).png) | Aggressive scan result B |
| ![Scan4C](scan4(C).png) | Aggressive scan result C |
| ![Scan4D](scan4(D).png) | Aggressive scan result D |
| ![Scan4E](scan4(E).png) | Aggressive scan result E |
| ![Scan4F](scan4(F).png) | Aggressive scan result F |
| ![Scan4G](scan4(G).png) | Aggressive scan result G |
| ![Scan4H](scan4(H).png) | Aggressive scan result H |
| ![Scan4I](scan4(I).png) | Aggressive scan result I |
| ![Scan4J](scan4(J).png) | Aggressive scan result J |
| ![Scan4K](scan4(K).png) | Aggressive scan result K |
| ![Scan4L](scan4(L).png) | Aggressive scan result L |

---

## 👨‍💻 Author
**Varun Devendra Garde**  
📍 Mumbai, India  
📧 varungarde451@gmail.com  

---

## ⚠️ Disclaimer
This project is created for **educational and research purposes only**.  
All scans were performed in a **controlled lab environment** (Metasploitable VM).  
🚫 Do not use these techniques on systems you do not own or have explicit permission to test.
