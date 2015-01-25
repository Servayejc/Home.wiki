
B1	3.3v		D-K  P033-ND + BAT-HLD-012-THM-ND
C1	0.1uF	
C2	100nF		Digi-Key BC1621-ND
C3	0.1uF	
C4	0.1uF	
C5	0.1uF	
C6	0.1uF	
C7	330uF		Digi-Key 399-3661-ND
C8	0.1uF		Digi-Key 718-1208-ND
C9	47uF		Digi-Key 399-3661-ND
C10	22pF	
C11	22pF	
C12	0.1uF	
C13	100nF	
C14	100nF	
C15	15pF	
C16	15pF	
C17	0.1uF	
C18	0.1uF	
C19	0.1uF	
C20	0.1uF	
D1			Digi-Key 641-1310-1-ND
D2	Red LED	
D3	Green LED	
D4	Yellow LED	
D5	Red LED	
D6			Digi-Key 641-1310-1-ND
J1			Digi-Key A98338-ND
J2			Digi-Key A98074-ND
J3			Digi-Key A98337-ND
J4	
J5			Digi-Key A98074-ND
J6		
J7		
J8	MagJack RJ45	Digi-Key 507-1445-nd
J9			Digi-Key A98337-ND
J10			Digi-Key A98074-ND
J11			Digi-Key A98074-ND
J12	
J13			Digi-Key CP-202A-ND
J1B			Digi-Key A98338-ND
J2B			Digi-Key A98074-ND
J6B			Digi-Key A98338-ND
J7B			Digi-Key A98337-ND
JP1		
JP2		
JP3		
JP4		
Q1	BS250		Degi-Key BS250P-ND
Q2	BS250		Digi-Key BS250P-ND
Q3	2N2222	
R1	4K7	
R2	4K7	
R4	2K2	
R5	2K2	
R7	220	
R8	220	
R9	220R	
R10	4k7	
 
R11	220	
R12	100R	
R13	1K	
R14	1K	
R16	47	
R17	47	
R18	18	
R19	47	
R20	47	
R21	220	
R22	220	
R23	2K4	
R24	10K	
SW1	Reset		Digi-Key 450-1650-ND
U1	ATMEGA1284	Digi-Key ATMEGA1284-PU-ND
U2	LM3940		Digi-Key 296-36109-5-ND
U3	DS1307		DigiKey DS1307+-ND
U4	LM7805		Digi-Key LM7805CT-ND
U5	PCA8574A	DigiKey 568-4236-5-ND
U6	PCA8574A	DigiKey 568-4236-5-ND
U7	ENC28J60	
U9	74LS125	
X1	32768 KHz	DigiKey 728-1000-ND
X2	16MHz		Digi-Key X1103-ND
X3	25MHz		Digi-Key X1103-ND



Microcontroller	ATmega1284p
Clock frequency	16MHz
Operating Voltage	5V
Input Voltage (recommended)	7-12V
Input Voltage (limits)	6-20V
Digital I/O Pins	40 (5 PWM output)
Analog I/O Pins	8 (10 bits resolution)
DC Current per I/O Pin	40 mA
Flash Memory	128 KB  of which 0.5 KB used by bootloader
SRAM	16 KB 
EEPROM	4 KB 
Ethernet	ENC28J60
SPI 	1
Serial TTL	2
TWI (I2C) 	1
1-Wire 	2



Ajout de Tempuino dans la liste des produits du IDE: 
Copier le répertoire Tempuino dans \Arduino\hardware\.
Démarrer Arduino IDE. 
Sélectionner Tools/Boards.
	Vérifier que Tempuino est dans la liste.

Installer les librairies:
	Buttons : à utiliser si on veut éviter les problèmes de rebonds des contacts.
	FullIP : remplace la librairie Ethernet pour le chip utilisé (ENC28J60). 
	MemoryFree : permet d’afficher la RAM disponible.
	OneWire : bibliothèque de communication OneWire (Thermomètres branchés sur J4).
	rtclib : bibliothèque pour gérer l’horloge temps réel.
	
	Copier les répertoires dans le répertoire \Arduino\Libraries.
 
 
 
B1	3.3v		D-K  P033-ND + BAT-HLD-012-THM-ND
C1	0.1uF	
C2	100nF		Digi-Key BC1621-ND
C3	0.1uF	
C4	0.1uF	
C5	0.1uF	
C6	0.1uF	
C7	330uF		Digi-Key 399-3661-ND
C8	0.1uF		Digi-Key 718-1208-ND
C9	47uF		Digi-Key 399-3661-ND
C10	22pF	
C11	22pF	
C12	0.1uF	
C13	100nF	
C14	100nF	
C15	15pF	
C16	15pF	
C17	0.1uF	
C18	0.1uF	
C19	0.1uF	
C20	0.1uF	
D1			Digi-Key 641-1310-1-ND
D2	Red LED	
D3	Green LED	
D4	Yellow LED	
D5	Red LED	
D6			Digi-Key 641-1310-1-ND
J1			Digi-Key A98338-ND
J2			Digi-Key A98074-ND
J3			Digi-Key A98337-ND
J4	
J5			Digi-Key A98074-ND
J6		
J7		
J8	MagJack RJ45	Digi-Key 507-1445-nd
J9			Digi-Key A98337-ND
J10			Digi-Key A98074-ND
J11			Digi-Key A98074-ND
J12	
J13			Digi-Key CP-202A-ND
J1B			Digi-Key A98338-ND
J2B			Digi-Key A98074-ND
J6B			Digi-Key A98338-ND
J7B			Digi-Key A98337-ND
JP1		
JP2		
JP3		
JP4		
Q1	BS250		Degi-Key BS250P-ND
Q2	BS250		Digi-Key BS250P-ND
Q3	2N2222	
R1	4K7	
R2	4K7	
R4	2K2	
R5	2K2	
R7	220	
R8	220	
R9	220R	
R10	4k7	
 
R11	220	
R12	100R	
R13	1K	
R14	1K	
R16	47	
R17	47	
R18	18	
R19	47	
R20	47	
R21	220	
R22	220	
R23	2K4	
R24	10K	
SW1	Reset		Digi-Key 450-1650-ND
U1	ATMEGA1284	Digi-Key ATMEGA1284-PU-ND
U2	LM3940		Digi-Key 296-36109-5-ND
U3	DS1307		DigiKey DS1307+-ND
U4	LM7805		Digi-Key LM7805CT-ND
U5	PCA8574A	DigiKey 568-4236-5-ND
U6	PCA8574A	DigiKey 568-4236-5-ND
U7	ENC28J60	
U9	74LS125	
X1	32768 KHz	DigiKey 728-1000-ND
X2	16MHz		Digi-Key X1103-ND
X3	25MHz		Digi-Key X1103-ND
 
 
Microcontroller	ATmega1284p
Clock frequency	16MHz
Operating Voltage	5V
Input Voltage (recommended)	7-12V
Input Voltage (limits)	6-20V
Digital I/O Pins	40 (5 PWM output)
Analog I/O Pins	8 (10 bits resolution)
DC Current per I/O Pin	40 mA
Flash Memory	128 KB  of which 0.5 KB used by bootloader
SRAM	16 KB 
EEPROM	4 KB 
Ethernet	ENC28J60
SPI 	1
Serial TTL	2
TWI (I2C) 	1
1-Wire 	2
	
 

Ajout de Tempuino dans la liste des produits du IDE: 
Copier le répertoire Tempuino dans \Arduino\hardware\.
Démarrer Arduino IDE. 
Sélectionner Tools/Boards.
	Vérifier que Tempuino est dans la liste.

Installer les librairies:
	Buttons : à utiliser si on veut éviter les problèmes de rebonds des contacts.
	FullIP : remplace la librairie Ethernet pour le chip utilisé (ENC28J60). 
	MemoryFree : permet d’afficher la RAM disponible.
	OneWire : bibliothèque de communication OneWire (Thermomètres branchés sur J4).
	rtclib : bibliothèque pour gérer l’horloge temps réel.
	
	Copier les répertoires dans le répertoire \Arduino\Libraries.
 
 
 
Signal	Conn.	Pin	Status	Used by	Jumper	Left	Right
 	 	 	 	 	 	 	 
Uploading	J3	 	Ok	 	 	 	 
 	 	 	 	 	 	 	 
Reset	J6	 	Ok	 	 	 	 
 	 	 	 	 	 	 	 
Power supply	J6	5V	Ok	 	JP3	J3	J13
Power supply	J6	3.3V	Ok	 	 	 	 
 	 	 	 	 	 	 	 
Ethernet 	J8	SMTP	Ok	 	 	 	 
Ethernet 	J8	Server HTTP	Ok	 	 	 	 
Ethernet 	J8	Client HTTP	Ok	 	 	 	 
Ethernet 	J8	Interrupt	Ok	 	JP4	INT0	Disabled
 	 	 	 	 	 	 	 
1-Wire	J4	Read I2 Address	Ok	 	 	 	 
1-Wire	J4	Read temp	Ok	 	 	 	 
 	 	 	 	 	 	 	 
I2C	J11	Extension A (X0-X7)	Ok	 	 	 	 
I2C	J9	Ext A interrupt	Ok	 	 	 	 
I2C	J11	Extension B (X8-X15)	Ok	 	 	 	 
I2C	J9	Ext B interrupt	Ok	 	 	 	 
I2C	 	RTC	Ok	 	 	 	 
I2C	J9	RTC interrupt	Ok	 	 	 	 
 	 	 	 	 	 	 	 
Analog 	J7	A0	Ok	 	 	 	 
Analog 	J7	A1	Ok	 	 	 	 
Analog 	J7	A2	Ok	 	 	 	 
Analog 	J7	A3	Ok	 	 	 	 
Analog 	J7	A4	Ok	 	JP1	A4	SDA
Analog 	J7	A5	Ok	 	JP2	A5	SCL
Analog 	J9	A6	Ok	 	 	 	 
Analog 	J9	A7	Ok	 	 	 	 
	 	 	 	 	 	 	 
Digital	J1	0	Ok	RXD	 	 	 
Digital	J1	1	Ok	TXD	 	 	 
Digital	J1	2	Ok	See JP4	 	 	 
Digital	J1	3	Ok	 	 	 	 
Digital	J1	4	Ok	 	 	 	 
Digital	J1	5	Ok	1-Wire B	 	 	 
Digital	J1	6	Ok	1-Wire A	 	 	 
Digital	J1	7	Ok	 	 	 	 
Digital	J2	8	Ok	 	 	 	 
Digital	J2	9	Ok	 	 	 	 
Digital	J2	10	Ok	Ethernet CS	 	 	 
Digital	J2	11	Ok	MOSI	 	 	 
Digital	J2	12	Ok	MISO	 	 	 
Digital	J2	13	Ok	SCK	 	 	 
Digital	J5	14	Ok	 	 	 	 
Digital	J5	15	Ok	 	 	 	 
Digital	J5	16	Ok	 	 	 	 
Digital	J5	17	Ok	 	 	 	 
Digital	J5	18	Ok	 	 	 	 
Digital	J5	19	Ok	 	 	 	 
Digital	J5	20	Ok	1-Wire SDA	 	 	 
Digital	J5	21	Ok	1-Wire SCL	 	 	 
Digital	J5	22	Ok	 	 	 	 
Digital	J5	23	Ok	 	 	 	 

