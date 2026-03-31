# cys2
Ex.No.: 1.A


IMPLEMENT SUBSTITUTION TECHNIQUE USING CAESAR CIPHER
Date:


AIM

To implement Caesar Cipher technique for encryption and decryption of a given text using a shift value in C.
ALGORITHM
Step 1: Start the program
Step 2: Read the input values for text and shift value(1-25). Step 3: Read the user’s choice.
Step 4: For Encrypting and Decrypting each character in the text:

	•	Check if the character is an alphabet.
	•	If uppercase, set base = 'A' or lowercase, set base = 'a'.
	•	If choice = 1 (Encrypt):
Replace character using
(character − base + shift) % 26 + base
	•	If choice = 2 (Decrypt):
Replace character using
(character − base − shift + 26) % 26 + base
	•	If any choice value other than 1 and 2 then display “Invalid Choice” Step 5: Display the resulting encrypted and decrypted text.
Sep 6: Stop the execution

PROGRAM CODING
#include <stdio.h>
#include <stdlib.h> 
#include <string.h>
#include <ctype.h>

// Function to encrypt text using Caesar Cipher 
void encrypt(char *text, int shift)
{
for (int i = 0; text[i] != '\0'; i++)
{
char ch = text[i]; if (isalpha(ch)) {
char base = isupper(ch) ? 'A' : 'a';
text[i] = (ch - base + shift) % 26 + base;
}
}
}


// Function to decrypt text using Caesar Cipher
void decrypt(char *text, int shift) {
for (int i = 0; text[i] != '\0'; i++) { 
char ch = text[i];
if (isalpha(ch)) {
char base = isupper(ch) ? 'A' : 'a';
text[i] = (ch - base - shift + 26) % 26 + base;
}
}
}
int main( ) {
char text[256]; 
int shift, choice;
printf("=== Caesar Cipher in C ===\n"); 
printf("Enter text (max 255 chars): ");

scanf(“%s”,text);
printf("Enter shift value (1-25): "); 
scanf("%d", &shift);
while(1)
{
printf("Choose operation:\n1. Encrypt\n2. Decrypt\n Enter choice: ");
scanf("%d", &choice);
if (choice == 1)
{
encrypt(text, shift); 
printf("Encrypted text: %s\n", text);
}
else if (choice ==2)
{
decrypt(text, shift); 
printf("Decrypted text: %s\n", text);
}
else
{
printf("Invalid Choice"); 
exit(1);
}
}
return 0;
}
---------------------------------------------------------------------------------------------------------------------------------------------
Ex.No.: 1.B

IMPLEMENT TRANSPOSITION TECHNIQUE USING RAILFENCE ROW & COLUMN TRANSFORMATION
Date:


AIM
To write a C program to implement the rail fence row & Column Transposition
technique.
ALGORITHM

STEP 1: Start the program

STEP 2: Read the input string.

STEP 3: Find the length of the string.

STEP 4: Encryption:

	•	Take characters at even positions and store them first.
	•	Then take characters at odd positions and append them.
	•	Display the ciphertext. STEP 5: Decryption:
	•	Divide the ciphertext into two halves.
	•	Place first half characters in even positions.
	•	Place second half characters in odd positions.
	•	Form the original text. STEP 6: Display the decrypted text. STEP 7: Stop the execution

PROGRAM CODING
#include<stdio.h>
#include<string.h> 
#include<stdlib.h> 
void main()
{
int i,j,k,l;
char a[20],c[20],d[20];
printf("\n\t\t RAIL FENCE TECHNIQUE"); 
printf("\n\n Enter the input string:"); 
scanf("%s",a);
l=strlen(a);
for(i=0,j=0;i<l;i++)
{
if(i%2==0) 
c[j++]=a[i];
}
for(i=0;i<l;i++)
{
if(i%2==1) 
c[j++]=a[i];
}
printf("\nCipher text after applying rail fence :");
printf("\n%s",c);
if(l%2==0)
k=(l/2);
else
k=(l/2)+1;
for(i=0,j=0;i<k;i++)
{
d[j]=c[i];
j=j+2;
}

for(i=k,j=1;i<l;i++)
{
d[j]=c[i]; 
j=j+2;
}
d[l]='\0';
printf("\n text after decryption:");
printf("%s",d);
}
--------------------------------------------------------------------------------------------------------------------------------------------
EX. No. : 2
DIFFIE-HELLMAN KEY EXCHANGE MECHANISM
DATE:


AIM

To write a program that implements the Diffie–Hellman Key Exchange algorithm using HTML and JavaScript.

ALGORITHM

Step 1: Start the program.

Step 2: Select a large prime number P and a primitive root G as public keys. These values are known to both users.
Step 3: Alice selects a private key a. Step 4: Bob selects a private key b.
Step 5: Alice computes her public key using the formula: A = Gᵃ mod P Step 6: Bob computes his public key using the formula: B = Gᵇ mod P Step 7: Alice and Bob exchange their public keys A and B.
Step 8: Alice computes the shared secret key using: K₁ = Bᵃ mod P Step 9: Bob computes the shared secret key using: K₂ = Aᵇ mod P Step 10: Verify that K₁ = K₂, which confirms successful key exchange. Step 11: Stop the program.

PROGRAM CODING
<!DOCTYPE html>
<html>
<body>
<script>
// This program calculates the key for two persons
// using the Diffie-Hellman Key Exchange algorithm
// Correct modular exponentiation function
  function power(a, b, p)
{
let result = 1; 
  a = a % p;
  while (b > 0) {
if (b % 2 === 1) {
result = (result * a) % p;
}
b = Math.floor(b / 2);
    a = (a * a) % p;
}
return result;
}


// Driver code
var P, G, x, a, y, b, ka, kb;
// Public keys P and G
P = parseInt(window.prompt("Enter value of P (Prime number): ")); 
document.write("The value of P: " + P + "<br>");
G = parseInt(window.prompt("Enter value of G (Primitive root): ")); 
document.write("The value of G: " + G + "<br>");
// Alice private key
a = parseInt(window.prompt("Enter private key for Alice: ")); 
document.write("The private key a for Alice: " + a + "<br>");

// Generate Alice public key 
x = power(G, a, P);
// Bob private key
b = parseInt(window.prompt("Enter private key for Bob: "));
document.write("The private key b for Bob: " + b + "<br>");
// Generate Bob public key 
y = power(G, b, P);
// Generate secret keys
ka = power(y, a, P); // Secret key for Alice
kb = power(x, b, P); // Secret key for Bob
document.write("Secret key for Alice is: " + ka + "<br>"); 
document.write("Secret key for Bob is: " + kb + "<br>");
</script>
</body>
</html>
--------------------------------------------------------------------------------------------------------------------------------------------
Ex.No. : 3 A
DICTIONARY ATTACK
DATE :

AIM
To implement a Dictionary Attack in Kali Linux using C.


ALGORITHM
Step 1: Start the program.
Step 2: Declare a character array to store the actual password
Step 3: Declare a two-dimensional character array to store the dictionary of passwords
Step 4: Find the total number of passwords in the dictionary

Step 5: Set a flag variable found = 0.
Step 6 For each password in the dictionary:

	•	Display the password being tried.
	•	Compare it with the actual password.
Step 7: If a match is found:
	•	Display “Password Cracked”.
	•	Set found = 1
	•	Print the matched password.
	•	Terminate the loop.
Step 8: If no match found in dictionary then display “Password not found in dictionary”.
Step 9: Stop the program.

PROGRAM CODING
#include <stdio.h> 
#include <string.h>
int main()
{
char actualPassword[] = "kali123"; 
char dictionary[][20] = {
"admin",
"root",
"toor",
"kali",
"kali123",
"password",
"123456"	};
int size = sizeof(dictionary) / sizeof(dictionary[0]); 
int found = 0;
printf("Starting Dictionary Attack (Linux)...\n\n");
for(int i = 0; i < size; i++)
{
printf("Trying password: %s\n", dictionary[i]); 
if(strcmp(actualPassword, dictionary[i]) == 0)
{
printf("\nPassword Cracked!\n");
printf("Password is: %s\n", dictionary[i]); 
found = 1;
break;
}
}


if(!found)
printf("\nPassword not found in dictionary.\n"); return 0;
}
--------------------------------------------------------------------------------------------------------------------------------------------
Ex.No. : 3 B

BRUTE FORCE ATTACK
DATE :

AIM
To demonstrate a Brute Force Attack in Linux using C.
ALGORITHM
Step 1: Start the program.
Step 2: Declare a character array to store the actual password
Step 3: Declare a character set containing lowercase alphabets (a to z).
Step 4: Declare a character array to store the guessed password.
Step 5: Generate all possible combinations of characters using nested loops.
Step 6: For each generated combination:
	•	Store the combination in the guess array.
	•	Compare the guess with the actual password using strcmp().
	•	Display the current guess
Step 7: If a match is found:
	•	Display “Password Found”.
	•	Print the correct password.
	•	Terminate the program.
Step 8: If no match is found then display “Password not found”.
Step 9: Stop the program.

PROGRAM CODING:
#include <stdio.h> 
#include <string.h> 
int main()
{
char actualPassword[] = "ab";
char charset[] = "abcdefghijklmnopqrstuvwxyz";
char guess[3];
printf("Starting Brute Force Attack (Linux)...\n\n");
for(int i = 0; i < 26; i++)
{
for(int j = 0; j < 26; j++)
{
guess[0] = charset[i]; 
guess[1] = charset[j];
guess[2] = '\0';
printf("Trying: %s\n", guess);
if(strcmp(guess, actualPassword) == 0)
{
printf("\nPassword Cracked!\n"); 
printf("Password is: %s\n", guess); 
return 0;
}
}
}

printf("\nPassword not found.\n"); return 0;
}
--------------------------------------------------------------------------------------------------------------------------------------------
Ex.No: 5

INSTALLATION OF ROOTKITS AND USING VARIOUS OPTIONS
Date:


AIM

To install and use the rootkit tool in Kali Linux to detect rootkits and unauthorized access attempts using standard security tools such as chkrootkit, rkhunter, and Lynis

ALGORITHM

Step 1: Start Kali Linux in VMware
Step 2: Install and run the Chkrootkit, tool to initiate a scan for potential rootkits present in the system.
Step 3: Verify the successful execution of Chkrootkit and check whether any rootkits have been detected in the system
Step 4: Install and Update rkhunter tool that reports file integrity status, hidden files, suspicious kernel modules, and configuration warnings.
Step 5: Install Lynis tool and run lynis security audit that generates a detailed system audit report highlighting potential security weaknesses and malware indicators.
Step 6: Stop the execution

PROGRAM CODING ROOTKIT COMMANDS:
chrootkit:
Download chkrootkit source code cd /opt
sudo wget ftp://ftp.chkrootkit.org/pub/seg/pac/chkrootkit.tar.gz

Extract the tar file
sudo tar -xvzf chkrootkit.tar.gz

Move into the directory cd chkrootkit-*
Run chkrootkit (IMPORTANT) sudo ./chkrootkit

rkhunter
Install required dependencies sudo apt update
sudo apt install wget perl -y
Download rkhunter source cd /opt
sudo wget https://downloads.sourceforge.net/project/rkhunter/rkhunter/1.4.6/rkhunter-1.4.6.tar.gz
Extract the archive
sudo tar -xvzf rkhunter-1.4.6.tar.gz cd rkhunter-1.4.6

Install rkhunter manually sudo ./installer.sh --install
Update database
sudo rkhunter --update
Initialize baseline
sudo rkhunter --propupd

Run scan
sudo rkhunter --check
--------------------------------------------------------------------------------------------------------------------------------------------
Ex.No.: 6

INTRUSION DETECTION SYSTEM USING SNORT
Date:


AIM
To demonstrate intrusion detection system using snort on Kali Linux by
detecting suspicious network activity and generating alerts.

ALGORITHM

STEP 1: Start Kali Linux in VMware. STEP 2: Install Snort IDS tool.
STEP 3: Configure Snort with the local network address. STEP 4: Test Snort configuration.
STEP 5: Run Snort in IDS mode. STEP 6: Create a custom IDS rule STEP 7: Generate network traffic.
STEP 8: Observe alerts generated by Snort. STEP 9: Observe alerts generated by Snort. STEP 10: Verify log files.

PROGRAM CODING:

Install Snort Command:
sudo wget https://archive.kali.org/archive-keyring.gpg -O /usr/share/keyrings/kali-archive-keyring.gpg
sudo apt update

sudo apt install snort -y
Sample Output:

Setting up snort (2.9.x) ... Snort successfully installed

Verify Snort Installation Command:
snort --version

Configure Snort Command:
sudo nano /etc/snort/snort.conf
Configuration Entry:

ipvar HOME_NET 192.168.1.0/24
Sample Output:

Configuration file updated successfully


Test Snort Configuration Command:
sudo snort -T -c /etc/snort/snort.lua

Sample Output:

Snort successfully validated the configuration!
Run Snort in Intrusion Detection System Mode Command:
sudo snort -c /etc/snort/snort.lua -i eth0
Sample Output:
Running in IDS mode...
--------------------------------------------------------------------------------------------------------------------------------------------
Ex.No:07

Secure Data Storage, Secure Data Transmission and Digital Signature using GnuPG
Date:


AIM
To demonstrate secure data storage, secure data transmission, and creation &
verification of digital signatures using the GnuPG cryptographic tool. ALGORITHM
STEP 1: Start Kali Linux in VMware.

STEP 2: Secure Data Storage
	•	Create a confidential file
	•	Encrypt the file using symmetric encryption
	•	Decrypt the file to retrieve original data STEP 3: Secure Data Transmission
	•	Generate public and private key pair
	•	Encrypt data using receiver’s public key
	•	Decrypt data using receiver’s private key STEP 4: Digital Signature
	•	Digitally sign a message using private key
	•	Verify the digital signature using public key

CODING:
PART A – Secure Data Storage (Symmetric Encryption) 
Step 1: Create a File
Command:
nano secret.txt
Content:
This is confidential data

Step 2: Encrypt the File 
Command:
gpg -c secret.txt
Sample Output:

Enter passphrase: 
Repeat passphrase:
Encrypted file created as:

secret.txt.gpg

Step 3: 
Decrypt the File 
Command:
gpg secret.txt.gpg
Sample Output:
Enter passphrase:
gpg: AES256 encrypted data

Step 4: 
Verify Decrypted File 
Command:
cat secret.txt
Sample Output:

This is confidential data

PART B – Secure Data Transmission (Asymmetric Encryption) 
Step 1: Generate GPG Key Pair
Command:
gpg --full-generate-key
Sample Output (Selections):
Please select key type: RSA and RSA
Key size: 2048
Key created successfully

Step 2: List Generated Keys 
Command:
gpg --list-keys
Sample Output:
pub rsa2048 2026-01-31 [SC]
uid Student <student@example.com>


Step 3: Encrypt File Using Public Key 
Command:
gpg -e -r "Student" secret.txt 
Sample Output: 
secret.txt.gpg created
Step 4: Decrypt File Using Private Key 
Command:
gpg -d secret.txt.gpg > decrypted.txt
Sample Output:

gpg: encrypted with 2048-bit RSA key


Step 5: Verify Decrypted Data 
Command:
cat decrypted.txt
Sample Output:
This is confidential data

PART C – Digital Signature Creation & Verification 
Step 1: Create Message File
Command:

nano message.txt
Content:

This message is digitally signed

Step 2: Create Digital Signature 
Command:
gpg --sign message.txt
Sample Output:
Enter passphrase:
message.txt.gpg created

Step 3: Verify Digital Signature 
Command:
gpg --verify message.txt.gpg
Sample Output:

Good signature from "Student <student@example.com>"





