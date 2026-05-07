This project demonstrates a basic Vulnerability Assessment and Penetration Testing (VAPT) scenario involving weak password authentication and brute-force attacks.

A vulnerable login system was developed using Python Flask, and the password was tested using Hydra to simulate a dictionary-based brute-force attack.

The project also demonstrates security improvements such as:

Strong password implementation
Account lockout
Rate limiting
Features
Flask-based login system
Weak password demonstration
Hydra brute-force attack simulation
Account lockout protection
Password strength testing
Rate limiting mechanism
Technologies Used
Technology	Purpose
Python	Backend programming
Flask	Web application framework
Hydra	Brute-force attack simulation
Windows Subsystem for Linux	Running Hydra on Windows
HTML	Login interface
Wordlist	Password attack input
Project Structure
project-folder/
│
├── app.py
├── wordlist.txt
├── README.md
└── screenshots/
Installation
1. Clone Repository
git clone <repository-url>
cd <repository-folder>
2. Install Python Dependencies
pip install flask
3. Run Flask Application
python app.py

Application runs at:

http://127.0.0.1:5000
Hydra Setup (WSL)

Install Hydra inside WSL Ubuntu:

sudo apt update
sudo apt install hydra -y
Create Wordlist
nano wordlist.txt

Example:

123
1234
12345
admin
password
Running the Brute Force Attack
hydra -s 5000 -l admin -P wordlist.txt 192.168.x.x http-post-form "/:username=^USER^&password=^PASS^:Login Failed"

Replace:

192.168.x.x

with your system IP address.

Expected Output
[5000][http-post-form] host: 192.168.x.x   login: admin   password: 12345
Security Improvements
Strong Password

Changed weak password:

12345

to:

A@9kL#72xZ
Account Lockout

Locks account after multiple failed attempts.

Rate Limiting

Introduces delay between failed login attempts.

Test Cases
Test Case	Result
Weak Password	Cracked Successfully
Strong Password	Attack Failed
Account Lockout	Attack Prevented
Rate Limiting	Attack Slowed
Educational Purpose

This project is intended only for:

cybersecurity learning
VAPT practice
authentication security demonstration

Do not use these techniques against unauthorized systems.

Author

Adi

License

This project is for educational and research purposes only.
