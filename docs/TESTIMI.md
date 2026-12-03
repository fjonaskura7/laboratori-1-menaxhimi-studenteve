# Raporti i Testimit të Aplikacionit
## Seminar–Laboratori 1
Lënda: Inxhinieri Programesh
Projekti: Menaxhimi i Studentëve
## 1. Qëllimi
Verifikimi i funksionaliteteve të aplikacionit
për menaxhimin e studentëve.
## 2. Mjedisi i testimit
- Platforma: StackBlitz
- Gjuhët: HTML, CSS, JavaScript
- Ruajtja e të dhënave: localStorage
- Versionimi: Git dhe GitHub
- Shfletuesi: Plotësohet nga studenti
## 3. Rastet e testimit
### TC-01 – Regjistrimi i studentit
Veprimi:
Regjistro "Arlind Alla".
Rezultati i pritshëm:
Studenti shfaqet në listë.
Rezultati aktual:
Studenti u regjistrua me sukses dhe u shfaq në listë.
Statusi: [PASS]
### TC-02 – Regjistrimi i dyfishtë
Veprimi:
Regjistro sërish "Arlind Alla".
Rezultati i pritshëm:
Shfaqet mesazh gabimi dhe studenti
nuk regjistrohet dy herë.
Rezultati aktual:
U shfaq mesazhi i gabimit dhe studenti
nuk u regjistrua dy herë.
Statusi: [PASS]
### TC-03 – Validimi i karaktereve
Veprimi:
Regjistro "Arlind123".
Rezultati i pritshëm:
Aplikacioni refuzon emrin.
Rezultati aktual:
Aplikacioni refuzoi emrin që përmbante numra.
Statusi: [PASS]
### TC-04 – Modifikimi i studentit
Veprimi:
Ndrysho "Arlind Alla" në "Arlind Hoxha".
Rezultati i pritshëm:
Lista përditësohet me emrin e ri.
Rezultati aktual:
Lista u përditësua me sukses me emrin e ri.
Statusi: [PASS]
### TC-05 – Fshirja e studentit
Veprimi:
Fshi studentin e regjistruar.
Rezultati i pritshëm:
Studenti largohet nga lista dhe
numri total zvogëlohet me një.
Rezultati aktual:
Studenti u largua nga lista dhe
numri total u zvogëlua me një.
Statusi: [PASS]
### TC-06 – Ruajtja e të dhënave
Veprimi:
Regjistro një student dhe rifresko faqen.
Rezultati i pritshëm:
Studenti mbetet i regjistruar.
Rezultati aktual:
Të dhënat mbetën të ruajtura pas rifreskimit të faqes.
Statusi: [PASS]
### TC-07 – Kërkimi i studentit
Veprimi:
Shkruaj një pjesë të emrit në kërkim.
Rezultati i pritshëm:
Shfaqen vetëm studentët që përputhen.
Rezultati aktual:
U shfaqën vetëm studentët që përputheshin me kërkimin.
Statusi: [PASS]
### TC-08 – Lista bosh
Veprimi:
Fshi të gjithë studentët.
Rezultati i pritshëm:
Shfaqet mesazhi:
"Nuk ka studentë të regjistruar."
Rezultati aktual:
U shfaq mesazhi:
"Nuk ka studentë të regjistruar."
Statusi: [PASS]
## 4. Përmbledhja e testimit
Numri i testeve: 8
Teste të suksesshme: [8]
Teste të dështuara: [0]
Problemet e identifikuara:
Nuk u evidentuan probleme funksionale gjatë
testimit përfundimtar .
## 5. Përfundime
Aplikacioni për menaxhimin e studentëve përmbush kërkesat funksionale të testuara të laboratorit. Funksionalitetet e regjistrimit, modifikimit, fshirjes, kërkimit, validimit dhe ruajtjes së të dhënave funksionojnë sipas rezultateve të pritshme.
Të gjitha rastet e testimit rezultuan të suksesshme.Gjatë testimit përfundimtar nuk u evidentuan probleme funksionale që kërkojnë korrigjime.
Si përmirësime të mundshme në të ardhmen mund të përmendim shtimin e të dhënave të tjera për studentët, përmirësimin e ndërfaqes grafike dhe përdorimin e një baze të dhënash për menaxhimin e informacionit.
