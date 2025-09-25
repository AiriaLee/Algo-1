# Algo-1
Proyek akhir algo 1
import os
import pandas as pd

baca_csv = pd.read_csv

kopi = {'kopi': ['Espresso', 'Double Espresso', 'Latte', 'Americano', 'Macchiato', 'Flat White', 'Cappuccino'],
        'harga': [10000, 12000, 11000, 12000, 13000, 13000, 12500]}
kopi_pd = pd.DataFrame(kopi)
kopi_pd.to_csv('menu_kopi.csv', index=False)
kopi_admin = {'kopi': ['Espresso', 'Double Espresso', 'Latte', 'Americano', 'Macchiato', 'Flat White', 'Cappuccino'],
              'harga': [10000, 12000, 11000, 12000, 13000, 13000, 12500],
              'stok' : [10,20,30,40,50,60,70]}
kopi_admin_pd = pd.DataFrame(kopi_admin)
kopi_admin_pd.to_csv('menu_kopi_admin.csv', index=False)
meja = {'Meja A': ['1','2','3','4','5'],
         'Meja B': ['1','2','3','4','5'],
         'Meja C': ['1','2','3','4','5']}
meja_pd = pd.DataFrame(meja)

def clearscreen():
    os.system('cls' if os.name == 'nt' else 'clear')
    
def baca_riwayat_pesanan():
    if os.path.exists('riwayat_pesanan.csv'):
        return baca_csv('riwayat_pesanan.csv')
    else:
        return pd.DataFrame(columns=['Kopi', 'Harga', 'Meja'])

#======================================================  
#=======================PEMBELI========================
#======================================================
def tampilan_menu_admin():
    print("+----------------------------------+")
    print("| Nama             | Harga  | Stok |")
    print("+----------------------------------+")
    for i, row in kopi_admin_pd.iterrows():
        print(f"| {row['kopi']:<16} | {row['harga']:<6} | {row['stok']:<4} |")
    print("+----------------------------------+")
    

def tampilan_meja():
    print("+---------+--------+--------+")
    print("| Meja A  | Meja B | Meja C |")
    print("+---------+--------+--------+")
    for i, row in meja_pd.iterrows():
        print(f"| {row['Meja A']:<7} | {row['Meja B']:<6} | {row['Meja C']:<6} |")
    print("+---------+--------+--------+")  
def tampilan_menu():
    print("+----+------------------+--------+")
    print("| No | Kopi             | Harga  |")
    print("+----+------------------+--------+")
    for i, row in kopi_pd.iterrows():
        print(f"| {i+1:<2} | {row['kopi']:<16} | {row['Harga']:<6} |")
    print("+----+------------------+--------+")
    
def pilih_meja(pesanan):
    tampilan_meja()
    pilihan = input("\nMasukkan nomor meja tempat anda duduk (misal: A1, B3, C5): ")

    if len(pilihan) >= 2 and pilihan[0].upper() in ['A', 'B', 'C'] and pilihan[1].isdigit():
        meja_terpilih = pilihan[0].upper() + pilihan[1]
        print(f"Anda duduk di meja {meja_terpilih}. Berikut pesanan Anda:")
        for item in pesanan:
            print(f"- {item['kopi']} (Rp{item['harga']})")
        total_harga = sum(item['harga'] for item in pesanan)
        print(f"Total harga: Rp{total_harga}")
        validasi = input("Apakah Anda yakin? (y/n): ")

        if validasi.lower() == 'y':
            print("Pesanan Diterima. Tunggu Pesanan, dan Lakukan Pembayaran")
            for item in pesanan:
                simpan_pesanan(item['kopi'], item['harga'], meja_terpilih)
        else:
            print("Silakan ulangi pemilihan meja.")
            pilih_meja(pesanan)
    else:
        clearscreen()
        print("Input tidak valid. Masukkan nomor meja yang benar.")
        pilih_meja(pesanan)

def menu_pembeli():
    clearscreen()
    print("Selamat Datang Di Menu CafeKlik")
    pesanan = []  
    total_harga = 0  

    while True:
        tampilan_menu()
        pilihan = input("\nMasukkan nomor kopi sesuai tabel di atas (atau ketik 'x' untuk menyelesaikan pesanan): ")

        if pilihan.lower() == 'x':
            if pesanan:  
                print("\nPesanan Anda:")
                for item in pesanan:
                    print(f"- {item['kopi']} (Rp{item['harga']})")
                print(f"Total harga: Rp{total_harga}")
                validasi = input("Apakah pesanan Anda sudah benar? (y/n): ")

                if validasi.lower() == 'y':
                    pilih_meja(pesanan)
                    break  
                else:
                    print("Silakan ulangi pemilihan menu.")
                    pesanan.clear()  
                    total_harga = 0  
            else:
                print("Anda belum memilih menu apa pun.")
            continue 

        if not pilihan.isdigit():
            print("Input tidak valid. Masukkan angka saja.")
            continue  
        

        pilihan = int(pilihan) - 1
        if 0 <= pilihan < len(kopi_pd):
            kopi_dipilih = kopi_pd.loc[pilihan, 'kopi']
            harga_dipilih = kopi_pd.loc[pilihan, 'Harga']
            print(f"\nAnda memilih: {kopi_dipilih} Dengan Harga Rp{harga_dipilih}")
            validasi = input("Apakah Anda ingin menambahkan menu ini ke pesanan Anda? (y/n): ")

            if validasi.lower() == 'y':
                pesanan.append({'kopi': kopi_dipilih, 'harga': harga_dipilih})
                total_harga += harga_dipilih
                print("Menu telah ditambahkan ke pesanan Anda.")
                
            else:
                print("Menu tidak ditambahkan.")
        else:
            print("Nomor yang dimasukkan tidak valid. Silakan coba lagi.")
    menuu()

def simpan_pesanan(nama_kopi, harga, meja_terpilih):
 
    pesanan = pd.DataFrame({
        'Kopi': [nama_kopi],
        'Harga': [harga],
        'Meja': [meja_terpilih]
    })
    
    pesanan.to_csv('riwayat_pesanan.csv', mode='a', header=not os.path.exists('riwayat_pesanan.csv'), index=False)
    print(f"Pesanan {nama_kopi} di meja {meja_terpilih} telah dicatat.")
            
def cek_atau_buat_data_pembeli():
    if not os.path.exists('data_pembeli.csv'):
        df_user = pd.DataFrame(columns=['username', 'password'])
        df_user.to_csv('data_pembeli.csv', index=False)

def simpan_reg_pembeli(username, password):
    df_user = baca_csv('data_pembeli.csv', dtype= {'username' : str, 'password' :str})
    if username in df_user['username']:
        print('Username Sudah Ada, Pakai Yang Lain')
        return False
    else:
        user_baru = pd.DataFrame({'username' : [username], 'password' : [password]})
        user_baru.to_csv('data_pembeli.csv', mode='a', header=False, index=False)
        return True

def reg_pembeli():
    clearscreen()
    cek_atau_buat_data_pembeli()
    username = input('Masukkan Username Baru : ').strip()
    password = input('Masukkan Password Baru : ').strip()
    if simpan_reg_pembeli(username, password):
        print('Registrasi Berhasil')
    else:
        print('Username Sudah digunakan')
        
def log_pembeli():
    clearscreen()
    cek_atau_buat_data_pembeli()
    username = input('Masukkan Username Anda : ').strip()
    password = input('Masukkan Password Anda : ').strip()
    df_user = baca_csv('data_pembeli.csv', dtype={'username': str, 'password' : str})
    if username in df_user['username'].values:
        user_data = df_user[df_user['username']== username]
        if user_data.iloc[0]['password'] == password:
            print('Login Berhasil')
            menuu()
        else:
            print('Password Salah')
    else:
        print('Username Salah')

def reg_log_pembeli():
    clearscreen()
    while True:
        print('Selamat Datang di Menu Penjualan!')
        print("+--+----------+")
        print('|1.| Register |')
        print('|2.| Login    |')
        print('|3.| Keluar   |')
        print("+--+----------+")
        input_menu = int(input("Masukkan Pilihan : "))
        if input_menu == 1:
            reg_pembeli()
        elif input_menu == 2:
            log_pembeli()
        elif input_menu == 3:
            print('Terima Kasih=, Silahkan Kembali Lagi : ')
            break
        else:
            clearscreen()
            print('Input kamu salah, silahkan ulangi : ')
def menuu():
    print('+-----------------+')
    print('| Menu Klick Cafe |')
    print('+---+-------------+')
    print('|1. | Pesan Kopi  |')
    print('|2. | Review Kopi |')
    print('|3. | Keluar      |')
    print('+---+-------------+')
    try:
        input_menuu = int(input('Pilih Sesuai Nomor di Atas'))
        if input_menuu == 1:
            menu_pembeli()
        elif input_menuu ==2:
            print("menu belum jadi")
            return menuu()
        elif input_menuu ==3:
            print("Terima Kasih, Silahkan Kembali lagi")
            reg_log_pembeli()
        else:
            print("Tidak Valid")
    except ValueError:
        print('Input tidak Valid')
#======================================================  
#=======================PEGAWAI========================
#======================================================
def menu_pegawai():
    while True:
        pesanan = baca_riwayat_pesanan()
        if not pesanan.empty:
            print("\n[!] Anda memiliki", len(pesanan), "pesanan baru yang menunggu!")
        
        print("\n=== Menu Pegawai ===")
        print("1. Lihat Daftar Pesanan Baru")
        print("2. Konfirmasi Pesanan")
        print("3. Keluar")
        choice = input("Pilih menu: ")

        if choice == "1":
            if pesanan.empty:
                print("\nTidak ada pesanan baru saat ini.")
            else:
                print("\n=== Daftar Pesanan Baru ===")
                for i, row in pesanan.iterrows():
                    print(f"- Meja {row['Meja']}: {row['Kopi']} (Rp{row['Harga']})")
        elif choice == "2":
            if pesanan.empty:
                print("\nTidak ada pesanan untuk dikonfirmasi.")
            else:
                print("\n=== Konfirmasi Pesanan ===")
                print(pesanan)
                konfirmasi = input("Masukkan nomor pesanan untuk dikonfirmasi (atau 'x' untuk batal): ")
                if konfirmasi.isdigit() and 0 <= int(konfirmasi) < len(pesanan):
                    pesanan = pesanan.drop(index=int(konfirmasi))
                    pesanan.to_csv('riwayat_pesanan.csv', index=False)
                    print("Pesanan berhasil dikonfirmasi.")
        elif choice == "3":
            print("Keluar dari menu pegawai.")
            break
        else:
            print("Pilihan tidak valid.")

def cek_atau_buat_data_pegawai():
    if not os.path.exists('data_pegawai.csv'):
        df_user = pd.DataFrame(columns=['username', 'password'])
        df_user.to_csv('data_pegawai.csv', index=False)

def simpan_reg_pegawai(username, password):
    df_user = baca_csv('data_pegawai.csv', dtype= {'username' : str, 'password' :str})
    if username in df_user['username']:
        print('Username Sudah Ada, Pakai Yang Lain')
        return False
    else:
        user_baru = pd.DataFrame({'username' : [username], 'password' : [password]})
        user_baru.to_csv('data_pegawai.csv', mode='a', header=False, index=False)
        return True
    
def reg_pegawai():
    clearscreen()
    cek_atau_buat_data_pegawai()
    username = input('Masukkan Username Baru : ').strip()
    password = input('Masukkan Password Baru : ').strip()
    if simpan_reg_pegawai(username, password):
        print('Registrasi Berhasil')
    else:
        print('Username Sudah digunakan')
        
def log_pegawai():
    clearscreen()
    cek_atau_buat_data_pegawai()
    username = input('Masukkan Username Anda : ').strip()
    password = input('Masukkan Password Anda : ').strip()
    df_user = baca_csv('data_pegawai.csv', dtype={'username': str, 'password' : str})
    if username in df_user['username'].values:
        user_data = df_user[df_user['username']== username]
        if user_data.iloc[0]['password'] == password:
            print('Login Berhasil')
            menu_pegawai()
        else:
            print('Password Salah')
    else:
        print('Username Salah')

def reg_log_pegawai():
    while True:
        print('Selamat Datang di Menu Penjualan!')
        print("+--+----------+")
        print('|1.| Register |')
        print('|2.| Login    |')
        print('|3.| Keluar   |')
        print("+--+----------+")
        input_menu = int(input("Masukkan Pilihan : "))
        if input_menu == 1:
            reg_pegawai()
        elif input_menu == 2:
            log_pegawai()
        elif input_menu == 3:
            print('Terima Kasih=, Silahkan Kembali Lagi : ')
            break
        else:
            clearscreen()
            print('Input kamu salah, silahkan ulangi : ')
            
#======================================================  
#=======================ADMIN==========================
#======================================================
def cek_atau_buat_data_admin():
    if not os.path.exists('data_admin.csv'):
        df_user = pd.DataFrame(columns=['username', 'password'])
        df_user.to_csv('data_admin.csv', index=False)

def simpan_reg_admin(username, password):
    df_user = baca_csv('data_admin.csv', dtype= {'username' : str, 'password' :str})
    if username in df_user['username']:
        print('Username Sudah Ada, Pakai Yang Lain')
        return False
    else:
        user_baru = pd.DataFrame({'username' : [username], 'password' : [password]})
        user_baru.to_csv('data_admin.csv', mode='a', header=False, index=False)
        return True

def reg_admin():
    clearscreen()
    cek_atau_buat_data_admin()
    username = input('Masukkan Username Baru: ').strip()
    password = input('Masukkan Password Baru: ').strip()
    if simpan_reg_admin(username, password):
        print('Registrasi Berhasil')
    else:
        print('Username Sudah digunakan')

def log_admin():
    clearscreen()
    cek_atau_buat_data_admin()
    username = input('Masukkan Username Anda: ').strip()
    password = input('Masukkan Password Anda: ').strip()
    df_user = baca_csv('data_admin.csv', dtype={'username': str, 'password' : str})
    if username in df_user['username'].values:
        user_data = df_user[df_user['username']== username]
        if user_data.iloc[0]['password'] == password:
            print('Login Berhasil')
            menu_admin()
        else:
            print('Password Salah')
    else:
        print('Username Salah')

def reg_log_admin():
    while True:
        print('Selamat Datang')
        print("+--+----------+")
        print('|1.| Register |')
        print('|2.| Login    |')
        print('|3.| Keluar   |')
        print("+--+----------+")
        input_menu = int(input("Masukkan Pilihan; "))
        if input_menu == 1:
            reg_admin()
        elif input_menu == 2:
            log_admin()
        elif input_menu == 3:
            print('Terima Kasih=, Silahkan Kembali Lagi')
            break
        else:
            clearscreen()
            print('Input kamu salah, silahkan ulangi')
        
def menu_admin():
    if not os.path.exists("menu_kopi_admin.csv"):
        print("File 'menu_kopi_admin.csv' tidak ditemukan. Membuat file baru.")
        kopi_admin_pd.to_csv("menu_kopi_admin.csv", index=False)

    menu_df = baca_csv("menu_kopi_admin.csv")

    while True:
        print("\n=== Menu Admin ===")
        print("1. Lihat menu")
        print("2. Tambah menu baru")
        print("3. Kurangi menu")
        print("4. Kelola stok")
        print("5. Keluar")

        pilihan = input("Pilih opsi (1-5): ")
        if pilihan == "1":
            tampilan_menu_admin()
        elif pilihan == "2":x
            nama = input("Masukkan nama menu baru: ")
            if nama in menu_df['kopi'].values:
                print("Menu sudah ada! Silahkan Cek Kembali.")
            else:
                try:
                    harga = int(input("Masukkan harga menu: "))
                    stok = int(input("Masukkan stok awal: "))
                    menu_baru = pd.DataFrame({'kopi': [nama], 'harga': [harga], 'stok': [stok]})
                    menu_df = pd.concat([menu_df, menu_baru], ignore_index=True)
                    menu_df.to_csv("menu_kopi_admin.csv", index=False)
                    print("Menu baru berhasil ditambahkan.")
                except ValueError:
                    print("Input tidak valid.")
        elif pilihan == "3" : 
            tampilan_menu_admin()
            menu_yang_akan_dihapus = input("masukkan nama menu : ")
            if menu_yang_akan_dihapus in tampilan_menu_admin() : 
                del tampilan_menu_admin()[menu_yang_akan_dihapus]
                print(f"menu '{menu_yang_akan_dihapus}' telah terhapus!")
            else : 
                print(f"menu '{menu_yang_akan_dihapus}' tidak ditemukan")
        elif pilihan == "5":
            print("Keluar dari menu admin.")
            break
        else:
            print("Pilihan tidak valid.")


def main_menu():
    while True:
        print('Selamat Datang di CafeKlik!')
        print("+--+-----------------+")
        print('|1.| Menu Admin      |')
        print('|2.| Menu Pegawai    |')
        print('|3.| Menu Pembeli    |')
        print("+--+-----------------+")
        input_menu = int(input("Masukkan Pilihan (1/2/3): "))
        if input_menu == 1:
            reg_log_admin()
        elif input_menu == 2:
            reg_log_pegawai()
        elif input_menu == 3:
            reg_log_pembeli()
            break
        else:
            clearscreen()
            print('Input kamu salah, silahkan ulangi : ')
main_menu()
