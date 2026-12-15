# cara-install-docker-ubuntu
cara install docker di ubuntu 24.04lts

1. Perbarui Sistem dan Instal Paket Pendukung
```
sudo apt update
sudo apt install -y ca-certificates curl

```
2. Tambahkan GPG Key Resmi Docker

Unduh dan simpan kunci GPG resmi Docker untuk memverifikasi keaslian paket:

```
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

```

3. Tambahkan Repositori Docker ke APT

Daftarkan repositori stabil Docker sesuai dengan versi Ubuntu yang digunakan:

```
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

```
4. Instal Docker Engine & Docker Compose
```
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

```
5. Verifikasi Instalasi
   ```
   sudo systemctl status docker
   sudo docker run hello-world

   ```
