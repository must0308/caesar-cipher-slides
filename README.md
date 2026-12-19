# caesar-cipher-slides
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Caesar Cipher | Information Security Lab</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Arial, sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #090909;
    color: #fff;
    line-height: 1.6;
}

header {
    background: linear-gradient(135deg, #250000, #8b0000, #dc143c);
    padding: 35px 20px;
    text-align: center;
    border-bottom: 3px solid #ff3333;
}

header h1 {
    font-size: 34px;
    letter-spacing: 2px;
}

header p {
    color: #ffe0e0;
    margin-top: 8px;
}

nav {
    background: #171717;
    padding: 15px;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 18px;
    position: sticky;
    top: 0;
    z-index: 10;
    border-bottom: 1px solid #7d1515;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 14px;
    font-weight: bold;
}

nav a:hover {
    color: #ff4444;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 25px 18px;
}

.section {
    background: #151515;
    border: 1px solid #492020;
    border-radius: 12px;
    padding: 25px;
    margin-bottom: 25px;
    box-shadow: 0 5px 18px rgba(255,0,0,0.08);
}

h2 {
    color: #ff4545;
    margin-bottom: 18px;
    border-bottom: 1px solid #652020;
    padding-bottom: 8px;
}

h3 {
    color: #ff7777;
    margin: 15px 0 8px;
}

p, li {
    color: #ddd;
    margin-bottom: 9px;
}

ul {
    padding-left: 23px;
}

textarea, input, select {
    width: 100%;
    padding: 13px;
    background: #080808;
    color: white;
    border: 1px solid #9b2525;
    border-radius: 7px;
    margin: 8px 0 15px;
    font-size: 15px;
}

textarea {
    min-height: 120px;
    resize: vertical;
}

label {
    color: #ffaaaa;
    font-weight: bold;
}

button {
    background: #c40000;
    border: none;
    color: white;
    padding: 12px 19px;
    margin: 5px 5px 5px 0;
    border-radius: 6px;
    cursor: pointer;
    font-weight: bold;
    transition: 0.3s;
}

button:hover {
    background: #ff3333;
    transform: translateY(-2px);
}

.secondary {
    background: #333;
}

.secondary:hover {
    background: #555;
}

.result {
    background: #080808;
    border: 1px solid #a52a2a;
    border-radius: 7px;
    padding: 15px;
    min-height: 55px;
    overflow-wrap: anywhere;
    color: #ff7777;
    margin-top: 12px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 18px;
}

.info-card {
    background: #202020;
    border-left: 4px solid #e32636;
    padding: 17px;
    border-radius: 7px;
}

.team-card {
    background: #202020;
    padding: 18px;
    border: 1px solid #702020;
    border-radius: 8px;
}

.team-card h3 {
    margin-top: 0;
}

footer {
    background: #180000;
    text-align: center;
    padding: 30px 15px;
    border-top: 2px solid #c40000;
}

footer h2 {
    border: none;
    color: #ff5555;
}

footer strong {
    color: white;
    letter-spacing: 1px;
}

.small {
    color: #aaa;
    font-size: 13px;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 12px;
}

th, td {
    border: 1px solid #642222;
    padding: 10px;
    text-align: left;
}

th {
    background: #680000;
}

td {
    background: #1d1d1d;
}

@media(max-width:600px) {
    header h1 {
        font-size: 24px;
    }

    nav {
        gap: 10px;
    }

    nav a {
        font-size: 12px;
    }

    .section {
        padding: 17px;
    }
}
</style>
</head>

<body>

<header>
    <h1>CAESAR CIPHER LAB</h1>
    <p>Information Security & Cryptography Project</p>
    <p>Encryption | Decryption | Security Analysis</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#lab">Cipher Lab</a>
    <a href="#algorithm">Algorithm</a>
    <a href="#attacks">Attacks</a>
    <a href="#countermeasures">Protection</a>
    <a href="#limitations">Limitations</a>
    <a href="#applications">Applications</a>
    <a href="#team">Team</a>
</nav>

<main class="container">

<section class="section" id="home">
    <h2>1. Introduction to Caesar Cipher</h2>

    <p>
        The Caesar Cipher is one of the oldest and simplest
        encryption techniques in cryptography. It is a
        substitution cipher in which every letter of the
        plaintext is shifted by a fixed number of positions
        in the alphabet.
    </p>

    <p>
        It is named after Julius Caesar, who historically
        used letter-shifting encryption for communication.
    </p>

    <div class="grid">
        <div class="info-card">
            <h3>Plaintext</h3>
            <p>The original readable message.</p>
        </div>

        <div class="info-card">
            <h3>Ciphertext</h3>
            <p>The encrypted message.</p>
        </div>

        <div class="info-card">
            <h3>Encryption Key</h3>
            <p>The number of alphabet positions to shift.</p>
        </div>
    </div>
</section>

<section class="section" id="lab">
    <h2>2. Interactive Caesar Cipher Lab</h2>

    <label for="plaintext">Enter your message:</label>

    <textarea id="plaintext"
        placeholder="Enter plaintext here..."></textarea>

    <label for="shift">Select Shift Key (0–25):</label>

    <input type="number" id="shift" min="0" max="25" value="3">

    <button onclick="encrypt()">Encrypt Message</button>

    <button onclick="decrypt()">Decrypt Message</button>

    <button class="secondary" onclick="resetLab()">Reset</button>

    <h3>Result:</h3>

    <div class="result" id="result">
        Your result will appear here.
    </div>

    <button onclick="copyResult()">Copy Result</button>

    <p class="small">
        Note: This lab preserves letter case and leaves
        spaces, numbers and special characters unchanged.
    </p>
</section>

<section class="section" id="algorithm">
    <h2>3. How the Algorithm Works</h2>

    <p>
        The Caesar Cipher replaces each alphabet letter
        with another letter by shifting it according
        to a numerical key.
    </p>

    <h3>Encryption Formula</h3>

    <p><strong>E(x) = (x + k) mod 26</strong></p>

    <h3>Decryption Formula</h3>

    <p><strong>D(x) = (x - k + 26) mod 26</strong></p>

    <p>
        Here, x represents the numerical position of a letter,
        k represents the shift key, and 26 is the number
        of letters in the English alphabet.
    </p>

    <h3>Example</h3>

    <table>
        <tr>
            <th>Plaintext</th>
            <td>HELLO</td>
        </tr>
        <tr>
            <th>Shift Key</th>
            <td>3</td>
        </tr>
        <tr>
            <th>Ciphertext</th>
            <td>KHOOR</td>
        </tr>
    </table>

    <h3>Alphabet Shift Example</h3>

    <p>Original: ABCDEFGHIJKLMNOPQRSTUVWXYZ</p>
    <p>Shift 3: DEFGHIJKLMNOPQRSTUVWXYZABC</p>
</section>

<section class="section" id="attacks">
    <h2>4. Attacks on Caesar Cipher</h2>

    <h3>A. Brute Force Attack</h3>

    <p>
        A brute-force attack tries all possible shift keys
        until a readable message is found. Since there are
        only 26 possible shifts, this cipher is easy to break.
    </p>

    <h3>Brute Force Demonstration</h3>

    <label for="attackText">Enter encrypted text:</label>

    <textarea id="attackText"
        placeholder="Enter ciphertext here..."></textarea>

    <button onclick="bruteForce()">Show All Possible Shifts</button>

    <div class="result" id="attackResult">
        Possible results will appear here.
    </div>

    <h3>B. Frequency Analysis Attack</h3>

    <p>
        Frequency analysis studies how often letters appear
        in ciphertext. In English, letters such as E, T,
        A and O are common. This information can help
        identify the shift key.
    </p>

    <h3>C. Known-Plaintext Attack</h3>

    <p>
        In this attack, an attacker already knows part of
        the original message and its encrypted version.
        Comparing the two messages can reveal the shift key.
    </p>
</section>

<section class="section" id="countermeasures">
    <h2>5. Countermeasures</h2>

    <ul>
        <li>Do not use Caesar Cipher for protecting sensitive information.</li>
        <li>Use modern encryption algorithms such as AES.</li>
        <li>Use strong and unpredictable cryptographic keys.</li>
        <li>Use authenticated encryption to protect confidentiality and integrity.</li>
        <li>Use secure communication protocols such as TLS.</li>
        <li>Keep encryption software and systems updated.</li>
    </ul>

    <p>
        Important: There is no practical way to make the
        traditional Caesar Cipher secure against its basic
        attacks while keeping its original algorithm.
        The proper solution is to use modern cryptography.
    </p>
</section>

<section class="section" id="limitations">
    <h2>6. Limitations and Drawbacks</h2>

    <ul>
        <li>Only 26 possible shift values exist.</li>
        <li>It is vulnerable to brute-force attacks.</li>
        <li>It is vulnerable to frequency analysis.</li>
        <li>It does not provide strong data security.</li>
        <li>It does not provide authentication.</li>
        <li>It does not protect message integrity.</li>
        <li>It is unsuitable for modern confidential communication.</li>
    </ul>
</section>

<section class="section" id="applications">
    <h2>7. Real-Life Applications</h2>

    <div class="grid">

        <div class="info-card">
            <h3>Historical Communication</h3>
            <p>
                Historically used to protect simple written
                military and political messages.
            </p>
        </div>

        <div class="info-card">
            <h3>Education</h3>
            <p>
                Used to teach beginners the basic concepts
                of encryption and decryption.
            </p>
        </div>

        <div class="info-card">
            <h3>Puzzles and Games</h3>
            <p>
                Used in educational puzzles, secret messages
                and cryptography challenges.
            </p>
        </div>

        <div class="info-card">
            <h3>ROT13</h3>
            <p>
                ROT13 is a Caesar Cipher variant that shifts
                English letters by 13 positions. It is used
                for simple text obfuscation, not security.
            </p>
        </div>

    </div>

    <p style="margin-top:18px;">
        <strong>Security Note:</strong>
        Traditional Caesar Cipher is not used to secure
        modern sensitive information because it can be
        broken easily.
    </p>
</section>

<section class="section" id="team">
    <h2>8. Project Team Members</h2>

    <p>Information Security Project — Caesar Cipher</p>

    <div class="grid">

        <div class="team-card">
            <h3>FATIMA NASIR</h3>
            <p>Roll No: 25011598-086</p>
        </div>

        <div class="team-card">
            <h3>RANA HASSAN SAEED</h3>
            <p>Roll No: 25011598-133</p>
        </div>

        <div class="team-card">
            <h3>HAFSA CHOUDHARY</h3>
            <p>Roll No: 25011598-142</p>
        </div>

        <div class="team-card">
            <h3>MUSTAQEEM KHAN</h3>
            <p>Roll No: 25011598-155</p>
        </div>

    </div>
</section>

<section class="section">
    <h2>9. Conclusion</h2>

    <p>
        The Caesar Cipher is an important historical
        encryption technique and a useful introduction
        to cryptography. It demonstrates how encryption
        and decryption work through letter substitution.
    </p>

    <p>
        However, its small key space and weaknesses make
        it unsuitable for modern information security.
        Modern encryption algorithms are required to
        protect sensitive information.
    </p>
</section>

</main>

<footer>
    <h2>CAESAR CIPHER LAB</h2>

    <p>Information Security & Cryptography Project</p>

    <p><strong>DEVELOPED BY HAFSA CHOUDHARY</strong></p>

    <p class="small">
        Educational Project | Caesar Cipher Demonstration
    </p>

    <p class="small">
        © 2026 Caesar Cipher Information Security Lab
    </p>
</footer>

<script>

function caesarCipher(text, shift) {

    shift = ((shift % 26) + 26) % 26;

    let result = "";

    for (let i = 0; i < text.length; i++) {

        let char = text[i];

        if (char >= 'A' && char <= 'Z') {

            let code = text.charCodeAt(i) - 65;

            result += String.fromCharCode(
                ((code + shift) % 26) + 65
            );

        } else if (char >= 'a' && char <= 'z') {

            let code = text.charCodeAt(i) - 97;

            result += String.fromCharCode(
                ((code + shift) % 26) + 97
            );

        } else {

            result += char;

        }
    }

    return result;
}

function getInputs() {

    let text = document.getElementById("plaintext").value;

    let shift = Number(document.getElementById("shift").value);

    if (document.getElementById("shift").value.trim() === "" ||
        !Number.isInteger(shift) || shift < 0 || shift > 25) {

        alert("Please enter a valid shift key between 0 and 25.");

        return null;
    }

    return {text, shift};
}

function encrypt() {

    let data = getInputs();

    if (data === null) return;

    let encrypted = caesarCipher(data.text, data.shift);

    document.getElementById("result").textContent = encrypted;
}

function decrypt() {

    let data = getInputs();

    if (data === null) return;

    let decrypted = caesarCipher(data.text, 26 - data.shift);

    document.getElementById("result").textContent = decrypted;
}

function resetLab() {

    document.getElementById("plaintext").value = "";

    document.getElementById("shift").value = 3;

    document.getElementById("result").textContent =
        "Your result will appear here.";

    document.getElementById("attackText").value = "";

    document.getElementById("attackResult").textContent =
        "Possible results will appear here.";
}

function copyResult() {

    let text = document.getElementById("result").textContent;

    if (text === "Your result will appear here.") {
        alert("There is no result to copy.");
        return;
    }

    if (navigator.clipboard && window.isSecureContext) {

        navigator.clipboard.writeText(text)
            .then(() => alert("Result copied successfully!"))
            .catch(() => fallbackCopy(text));

    } else {

        fallbackCopy(text);

    }
}

function fallbackCopy(text) {

    let area = document.createElement("textarea");

    area.value = text;

    document.body.appendChild(area);

    area.select();

    try {
        document.execCommand("copy");
        alert("Result copied successfully!");
    } catch (error) {
        alert("Copy failed. Please select and copy the result manually.");
    }

    area.remove();
}

function bruteForce() {

    let text = document.getElementById("attackText").value;

    if (text.trim() === "") {

        alert("Please enter ciphertext first.");

        return;
    }

    let output = "";

    for (let shift = 0; shift < 26; shift++) {

        let decrypted = caesarCipher(text, 26 - shift);

        output +=
            "Shift " + shift + ": " +
            escapeHTML(decrypted) + "\n\n";

    }

    document.getElementById("attackResult").textContent = output;
}

function escapeHTML(text) {

    return text.replace(/[&<>"']/g, function(char) {

        const entities = {
            "&": "&amp;",
            "<": "&lt;",
            ">": "&gt;",
            '"': "&quot;",
            "'": "&#39;"
        };

        return entities[char];

    });
}

</script>

</body>
</html>
