# Web Application Vulnerability Testing Lab using Burp Suite and DVWA

## Objective
Learn to identify web application vulnerabilities using Burp Suite and Damn Vulnerable Web Application (DVWA) on a Windows VM.

---

## Requirements
- Windows VM with DVWA installed
- Kali Linux VM with Burp Suite installed
- [Instructional Video Link](#) *(insert actual link)*

---

## Part 1: Installing and Setting Up DVWA on Windows VM

### Step 1: Install XAMPP
1. Download XAMPP from [https://www.apachefriends.org](https://www.apachefriends.org)
2. Run the installer and follow the default installation steps.
3. Once installed, open the XAMPP Control Panel.

### Step 2: Install DVWA
1. Download DVWA from [https://github.com/digininja/DVWA](https://github.com/digininja/DVWA)
2. Extract the DVWA folder into the `htdocs` directory of your XAMPP installation (usually `C:\xampp\htdocs`).
3. Rename the folder to `DVWA`.
4. Open `C:\xampp\htdocs\DVWA\config\config.inc.php` and configure the database credentials:
   ```php
   $_DVWA[ 'db_user' ] = 'root';
   $_DVWA[ 'db_password' ] = '';
   ```
5. Start **Apache** and **MySQL** in the XAMPP Control Panel.
6. Visit `http://localhost/DVWA/setup.php` to create the database.
7. Click *Create / Reset Database*.

### Step 3: Get Your IP Address
1. Open Command Prompt and type:
   ```
   ipconfig
   ```
2. Note the "IPv4 Address" under your network adapter. Example: `192.168.1.100`

---

## Part 2: Accessing DVWA from Kali Linux
1. On Kali Linux, open Firefox.
2. Visit: `http://<Windows-IPv4-Address>/DVWA/login.php`
3. If the page doesn’t load:
   - Ensure Apache and MySQL are running.
   - Temporarily disable the Windows firewall or allow connections through port 80.

---

## Part 3: Setting Up Burp Suite
1. Open the Kali applications menu and launch **Burp Suite**.
2. On first launch:
   - Accept the Community Edition warning.
   - Choose **Temporary Project** → **Use Burp Defaults** → **Start Burp**.
   - Dismiss any additional warnings.

---

## Part 4: Using Burp's Built-in Browser
1. Go to **Proxy** → **Intercept** in Burp Suite.
2. Go to **Target** → click **Open Browser**.
3. Set a browser password if prompted.

---

## Part 5: Logging into DVWA
1. In Burp's browser, go to:
   ```
   http://<Windows-IPv4-Address>/DVWA/login.php
   ```
2. Login using:
   - Username: `admin`
   - Password: `password`
3. Click **DVWA Security** in the menu and set the security level to **Low**.
4. Navigate to the **Brute Force** page.

---

## Part 6: Capturing Login Request
1. In Burp Suite, ensure **Intercept is ON** in the Proxy tab.
2. Submit a fake login (e.g., any dummy username and password).
3. Capture the request — screenshot this for **Deliverable-1**.

---

## Part 7: Brute Force with Intruder

### Step 1: Send Request to Intruder
1. Go to **Proxy** → **HTTP History**.
2. Right-click the login request → **Send to Intruder**.

### Step 2: Configure Positions
1. In the **Intruder** tab → **Positions**:
   - Clear all `§` symbols.
   - Highlight only the username and password values.
   - Click **Add §** for each.

### Step 3: Set Payloads
1. Go to **Payloads** tab.
2. Set `Payload Set` to **1** and add:
   - `admin`, `password`, `1234`, `username`, `user`
3. Repeat for `Payload Set` 2 (password field).
4. Set **Attack type** to **Cluster bomb**.

### Step 4: Start Attack
1. Click **Start attack**.
2. Accept any warnings about Community Edition limitations.

### Deliverables:
- **Deliverable-2:** Note the variables being brute-forced (username and password).
- **Deliverable-3:** Identify successful login combo by looking for different content length.
- **Deliverable-4:** Screenshot the **Response** tab showing `Welcome to the password protected area admin`.

---

## Bonus: More Use Cases for Burp Suite
- **Spidering** a site to discover all pages.
- **Repeater** for manual request testing.
- **Scanner** (Pro only) to auto-detect vulnerabilities.
- **Comparer** to analyze subtle differences in requests/responses.
- **Decoder** for encoding/decoding data.
- **Extender** to add Burp extensions for custom functionality.

---

## Tips
- Always ensure Intercept is turned **OFF** after capturing requests.
- Use Burp's built-in browser to avoid manual proxy configuration.
- Reset DVWA database between sessions if needed.

---
