# TryHackme — HashHunt — Write-up| Hussein Ibrahim

<p align="center">
<img width="530" height="478" alt="image" src="https://github.com/user-attachments/assets/4c62e351-c7ae-47b1-9d13-e7fbcd575d58" />
</p>

Hello everyone — welcome to HashHunt, a beginner-friendly challenge designed to introduce you to the world of hash cracking.
This room is intentionally simple but built to help you develop core skills in recognizing, analyzing, and cracking different types of password hashes.

You’ll learn how to identify hash formats, understand how salts affect hashing, and crack real hashes using tools like Hashcat, John the Ripper, or online cracking platforms.

Take your time, be observant, and enjoy the thrill of cracking your first hashes.
Good luck — and happy hunting!

## Level 1 — Identify the Hash
### **Question 1**

**Hash:** `e5d8870e5bdd26602cab8dbe07a942c8669e56d6`

You’re given a hash. Identify what type of hash it is.
<p align="center">
<img width="622" height="328" alt="image" src="https://github.com/user-attachments/assets/7b9a8edd-2e42-4c4c-9800-07162c1fc9bb" />
</p>

> **Q1 Answer: SHA1**

### **Question 2**

**Hash:** `b5ef37e9b4b066f667dd5b635f48495a`

Based on given hash, what type of hash does this appear to be?
<p align="center">
<img width="673" height="104" alt="image" src="https://github.com/user-attachments/assets/edeba419-35fb-4685-b519-3199e7d3e661" />
</p>

*Online service:*  [hash identifier](https://hashes.com/en/tools/hash_identifier)


> **Q2 Answer: MD5**

### **Question 3**

what type of hash does this appear to be?

**Hash:** `0A8E050177B3A4CFEDD5F29E83B17096`

<p align="center">
<img width="672" height="111" alt="image" src="https://github.com/user-attachments/assets/c96d6e41-1376-4815-bfd9-6828d8a96419" />
</p>

> **Q3 Answer: NTLM**

### **Question 4:**

based on your answer for what does it stand for ?

> **Q4 Answer: New Technology LAN Manager**

### **Question 5**

Identify what type of hash it is.

**Hash:** `$6$tryhackme$xvGDq/bmyeWT75aYWxm7E55y9xXz5iPCgLdxfarS55Vv6wLKh.uFR4RYhyJBiA1FtYWpwmexo4iK6tGBmnuEK0`

<p align="center">
<img width="720" height="58" alt="image" src="https://github.com/user-attachments/assets/0f8c73f6-21d4-4991-a203-49e5ba4e51dc" />
</p>

> **Q5 Answer: SHA512crypt**

### **Question 6**

Use your favorite cracking tool to find the original password.

**Hash:** `e7a48b3b373a1a15844379f47761d44e70a899b8e85708584e5627e881d8af9fec3baac8b877511a9c080fae638b125add08da603dd172ebfd46926c1a8c24a9`
<p align="center">
<img width="720" height="64" alt="image" src="https://github.com/user-attachments/assets/88fedeec-e4e2-4548-b822-811a60e3c141" />

<img width="720" height="74" alt="image" src="https://github.com/user-attachments/assets/4b5d47c1-7cda-41a2-a2dc-c186c4325165" />

<img width="720" height="74" alt="image" src="https://github.com/user-attachments/assets/706cb527-4869-4b7b-b04b-de914a26d4ca" />
</p>


```bash
hashcat -a 0 -m 1700 sha512.hash /usr/share/wordlists/rockyou.txt -O
```

<p align="center">
<img width="720" height="41" alt="image" src="https://github.com/user-attachments/assets/e4fba36a-b39b-4c8f-896d-d005f7f1174f" />
</p>

> **Q6 Answer: skylar02**

## Level 2 — The First Crack

### **Question 1**

**Hash:** `72dd081956fb86e8e867a6cf90bdea48`

<p align="center">
<img width="672" height="111" alt="image" src="https://github.com/user-attachments/assets/6fd1365b-9e43-4d41-9208-ef027d53a634" />
<img width="720" height="419" alt="image" src="https://github.com/user-attachments/assets/87bba7ae-e64d-4d57-99b9-579000879e62" />
</p>

```bash
hashcat -a 0 -m 0 md5.hash /usr/share/wordlists/rockyou.txt -O
```

<p align="center">
<img width="720" height="592" alt="image" src="https://github.com/user-attachments/assets/3fbc747a-819d-42e7-b1a9-10cd4368a211" />
</p>

> **Q1 Answer: kittykat1**

### **Question 2**

**Hash:** `cc2b1412824052f825a05dc864ea22e1`

<p align="center">
<img width="673" height="109" alt="image" src="https://github.com/user-attachments/assets/3b80f754-e853-4fbf-967c-05cdc32c2b6f" />
<img width="720" height="68" alt="image" src="https://github.com/user-attachments/assets/17f99921-bc4d-450f-ae7d-5060c366d94f" />
</p>

```bash
hashcat -a 0 -m 900 md4.hash /usr/share/wordlists/rockyou.txt -O
```
<p align="center">
<img width="720" height="599" alt="image" src="https://github.com/user-attachments/assets/d76f1110-3d7c-43e4-a37c-63eb8e2ea51a" />
</p>

> **Q2 Answer: gasparin**

### **Question 3**
**Hash:** `75779d7f7a29d8c7382327de1d3ab2e95c07ad11`

<p align="center">
<img width="670" height="107" alt="image" src="https://github.com/user-attachments/assets/a779a1ef-c4b3-4e26-b372-bab609737c66" />
<img width="720" height="371" alt="image" src="https://github.com/user-attachments/assets/49f90cb3-2a23-4313-a51a-2b0385a77030" />
</p>

```bash
hashcat -a 0 -m 100 sha1.hash /usr/share/wordlists/rockyou.txt -O
hashcat -a 0 -m 100 sha1.hash  --show
```

<p align="center">
<img width="537" height="77" alt="image" src="https://github.com/user-attachments/assets/8544d3bd-eac9-4f9d-869d-af4ffba43795" />
</p>

> **Q3 Answer: alex2004**


### **Question 4**

**Hash:** `4a1e02106990a22237cc8c36dcd5560010e4bca8663255c2d2708f6d99ede10df64e62036bd8442dbf38fb64f5ed9ce1ac6d1ebdec0fe03bda7d2d7f126b1c7c`

<p align="center">
<img width="720" height="101" alt="image" src="https://github.com/user-attachments/assets/1a4ee8bd-aeff-42ef-b1b3-419375854a29" />

<img width="720" height="72" alt="image" src="https://github.com/user-attachments/assets/cddc3620-e04f-4324-a1b1-050919f84014" />
</p>


```bash
hashcat -a 0 -m 1700 sha512.hash /usr/share/wordlists/rockyou.txt -O
```

<p align="center">
<img width="720" height="352" alt="image" src="https://github.com/user-attachments/assets/8ce75cf6-72b2-404f-bd43-6eac57c43897" />
</p>


> **Q4 Answer: sacha1**

### **Question 5**

**Hash:** `401761c75bb4aa058203bef290d856e8:tryhackme`

**Salt:** `tryhackme`

<p align="center">
<img width="671" height="173" alt="image" src="https://github.com/user-attachments/assets/b0a3340e-6aa0-4958-b6b8-86dffbb8fe19" />
<img width="720" height="215" alt="image" src="https://github.com/user-attachments/assets/dc7e3c2b-bc6d-4fc1-9c3a-2424f8c6ca3f" />
</p>

**[Hashcat Generic hash types](https://hashcat.net/wiki/doku.php?id=example_hashes)**

```bash
echo '401761c75bb4aa058203bef290d856e8:tryhackme' > md5Salt.hash
```
```bash
hashcat -a 0 -m 20 md5Salt.hash /usr/share/wordlists/rockyou.txt -O
```

<p align="center">
<img width="548" height="78" alt="image" src="https://github.com/user-attachments/assets/66fbc089-07bf-47ce-a968-457a0232b3f4" />
</p>


> **Q5 Answer: 29021988**

### **Question 6**

**Hash:** `$6$crackme$ND/ckFT/mxQHnSI8AnLpas1rwPxBAgSfZMwM4m/Yj9phG/hBa7oRqAn2iWIapSim.XjTCPZWIOkW82iMpjVjh/`

**Salt:** `crackme`

<p align="center">
<img width="720" height="115" alt="image" src="https://github.com/user-attachments/assets/a6affe38-ef45-4f8a-bda6-18479832ee2d" />
</p>

```bash
hashcat -a 0 -m 1800 sha512crypt.hash /usr/share/wordlists/rockyou.txt -O
```

<p align="center">
<img width="720" height="359" alt="image" src="https://github.com/user-attachments/assets/a478b492-041b-4936-9544-11f52e69af51" />
</p>


> **Q6 Answer: hussein22**

### Question 7

**Hash:** `$2a$12$L4s5pGkanhrLdXJkXn27XeqN.12jKkBM1JjwEHu1/2D/PqAinfHta`

<p align="center">
<img width="720" height="138" alt="image" src="https://github.com/user-attachments/assets/d74008bd-8d40-465f-9d18-361f388f918c" />
<img width="720" height="159" alt="image" src="https://github.com/user-attachments/assets/5c328250-a831-44a8-ad3b-ef26551e796f" />
</p>

```bash
hashcat -a 0 -m 3200 bcrypt.hash /usr/share/wordlists/rockyou.txt -O
```

<p align="center">
<img width="720" height="200" alt="image" src="https://github.com/user-attachments/assets/63939a0f-2be7-499a-ac23-d2c821ba054f" />
</p>



> **Q7 Answer: FT3@BB5#au**

### Question 8

**Hash:** `$5$YBh8E8gU9lse.JDOpAz3yEUGG1l1zp4pnlPSs0znQ12`

**Salt:** `trycrackme`

**Rounds:** `5000`

<p align="center">
<img width="696" height="756" alt="image" src="https://github.com/user-attachments/assets/b3001cfb-e049-4c50-a8fe-9eac0c60de2e" />
</p>

So, hash will be : $5$rounds=5000$trycrackme$YBh8E8gU9lse.JDOpAz3yEUGG1l1zp4pnlPSs0znQ12

<p align="center">
<img width="720" height="90" alt="image" src="https://github.com/user-attachments/assets/4d6e1fdd-da95-4137-835a-1c7197f4f956" />
</p>

```bash
hashcat -a 0 -m 7400 sha256crypt.hash /usr/share/wordlists/rockyou.txt -O
```

<p align="center">
<img width="720" height="374" alt="image" src="https://github.com/user-attachments/assets/b752c84c-64be-4001-b456-1006ea4e9027" />
</p>

> **Q8 Answer: congratulations**

___

> ## Congratulations, You’ve successfully cracked the challenge. Well played!
> 🔗 Ready to begin? [Click here](https://tryhackme.com/room/HashHunt) to start the challenge.




