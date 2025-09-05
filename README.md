# Taş Kağıt Makas - Online (ASP.NET MVC + MSSQL)

Bu proje, klasik **Taş-Kağıt-Makas** oyununun web tabanlı (ASP.NET MVC + MSSQL) versiyonudur.  
Oyuncular oda kodu ile birbirine bağlanır, seçimlerini yapar ve sonuç gerçek zamanlı olarak ekrana yansır.

---

## 🚀 Özellikler
- ASP.NET MVC ile backend
- MSSQL veritabanı (Rooms & Players tabloları)
- AJAX kullanılarak "gerçek zamanlıya yakın" oyun deneyimi
- Oda oluşturma ve oda kodu ile katılma
- Aynı bilgisayarda veya farklı cihazlarda oda kodunu kullanarak oynama

---

## 🗄️ Veritabanı Kurulumu

```sql
CREATE DATABASE TasKagitMakas;
GO

USE TasKagitMakas;
GO

CREATE TABLE Rooms (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    RoomCode NVARCHAR(10) UNIQUE NOT NULL,
    CreatedAt DATETIME DEFAULT GETDATE()
);

CREATE TABLE Players (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    RoomId INT NOT NULL FOREIGN KEY REFERENCES Rooms(Id),
    PlayerName NVARCHAR(50) NOT NULL,
    Choice NVARCHAR(10) NULL,
    JoinedAt DATETIME DEFAULT GETDATE()
);
