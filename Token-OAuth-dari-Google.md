# Cara ambil token

1. Buka "Google OAuth Playground" di https://developers.google.com/oauthplayground/
2. Di kiri pada step 1, cari kelompok ini: Google OAuth2 API v2

3. Di dalamnya centang:
* openid
* https://www.googleapis.com/auth/userinfo.email
* https://www.googleapis.com/auth/userinfo.profile

4. Klik Authorize APIs
<img width="479" height="487" alt="image" src="https://github.com/user-attachments/assets/6eb211d8-ef71-4b50-b082-562e93f2d4a9" />

5. Login
<img width="752" height="224" alt="image" src="https://github.com/user-attachments/assets/509a19d4-f786-4766-ad9f-34d968b5d5e3" />
<img width="988" height="321" alt="image" src="https://github.com/user-attachments/assets/702ebec5-cfca-49ca-90f4-65272d66a943" />

6. Klik Exchange authorization code for tokens
<img width="473" height="573" alt="image" src="https://github.com/user-attachments/assets/e02338f7-9b77-4ded-9fbd-da7dbcc653ad" />

7. Salin ID Token (id_token)
<img width="1387" height="777" alt="image" src="https://github.com/user-attachments/assets/6d1306bd-5bcf-445b-991e-96e0d60492cf" />


# Cara pakai token di Postman

1. Pilih HTTP Method beserta URL yang membutuhkan otorisasi dengan token. Sebagai contoh, POST (tambah data)

2.  Masukkan ke header ketika ingin akses API yang membutuhkan token. Masukkan key dan value:
   - Authorization = Bearer <id_token>
   - Content-Type = application/json
<img width="874" height="308" alt="image" src="https://github.com/user-attachments/assets/64416194-e4d9-4d4f-892a-f7cb45f8703c" />

3. Masukkan data yang diinginkan pada Body

4. Jika berhasil, POSTMAN akan memberikan informasi HTTP Code OK (Misal code 200)
<img width="782" height="623" alt="image" src="https://github.com/user-attachments/assets/cbff5b35-e198-4edf-b2dc-0e67699340fa" />

