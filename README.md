# Paradoks
## Architecture Summary
- Backend: Java 21 and Spring Boot
- Frontend: React and Vite
- Database: PostgreSQL and H2 Database
## GO Product Roadmap
|                | November | December | January |
|:---------------| :--- | :--- | :--- |
| **Release**  | Club Introductions | Student Operations | Events and Messaging |
| **Goal**       | Enable clubs to open memberships and introduce themselves | Enable students to register and join clubs | Enable clubs to share events and allow users to communicate via messaging |
| **Features** | - Club membership operations<br>- Customized club pages | - Student membership operations<br>- Personal student profiles<br>- Club joining operations | - Club events<br>- Club posts<br>- User-to-user messaging |
| **Metrics**  | - Club enrollments | - Increased club enrollment count compared to previous month<br>- Student enrollments | - Increased student enrollment count compared to previous month<br>- Active club posts and events<br>- Active communication between clubs and users |
## Setup
### Backend
To set up the backend, you can start the system directly via the `AgileProjectApplication` class using IntelliJ IDEA in the `backend` directory,
or build the project from the same directory using `mvn clean compile`.
### Frontend
To set up the frontend, navigate to the `frontend` folder and run `npm i` followed by `npm run dev` to start the system.
### Database
PostgreSQL is used for the database. An example of starting the database via Docker is as follows.

NOTE: The variables used here serve as environment variables for the backend. Please make sure these variables match the `backend/.env` file.
```bash
docker run --name agile-postgres \
            -e POSTGRES_USER=agile \
            -e POSTGRES_PASSWORD='agile123!' \
            -e POSTGRES_DB=agiledb \
            -p 5432:5432 \
            -d postgres:15
```
## Environment
Our application requires two separate variable environments for the backend and frontend.
These variable files are `.env` files located in the root directory of each project.
### Frontend
It is sufficient to enter the URL of our backend server.
#### Example
```.env
VITE_API_URL=http://127.0.0.1:8080
```
### Backend
We need to enter the URL of our frontend application and the database credentials.
The environment variables added to the `.env` file must also be registered into the system via the `AgileProjectApplication` class.
#### Example
```.env
FRONTEND_URL=http://127.0.0.1:5173
DB_HOST=localhost:5432
DB_DATABASE=agiledb
DB_USERNAME=agile
DB_PASSWORD=agile123!
```

# Paradoks

## Mimari Özeti

- Backend: Java 21 ve Spring Boot
- Frontend: React ve Vite
- Veritabanı: PostgreSQL ve H2 Database

## GO Product Roadmap

|                | Kasım | Aralık | Ocak |
|:---------------| :--- | :--- | :--- |
| **Sürüm**  | Kulüp Tanıtımları | Öğrenci İşlemleri | Etkinlikler ve Mesajlaşma |
| **Amaç**       | Kulüplerin üyelik açabilmelerini ve tanıtımlarını yapabilmelerini sağlamak | Öğrencilerin üyelik açabilmelerini ve kulüplere katılabilmelerini sağlamak | Kulüplerin etkinliklerini paylaşabilmelerini ve kullanıcıların mesajlaşarak iletişim kurabilmelerini sağlamak |
| **Özellikler** | - Kulüp üyelik işlemleri<br>- Özelleştirilmiş kulüp sayfaları | - Öğrenci üyelik işlemleri<br>- Kişisel öğrenci profilleri<br>- Kulüplere katılım işlemleri | - Kulüp etkinlikleri<br>- Kulüp gönderileri<br>- Kullanıcılar arası mesajlaşma |
| **Metrikler**  | - Kulüp katılımları | - Önceki aya göre artmış kulüp katılım sayısı<br>- Öğrenci katılımları | - Önceki aya göre artmış öğrenci katılım sayısı<br>- Aktif kulüp paylaşımları ve etkinlikleri<br>- Kulüpler ve kullanıcılar arasında aktif iletişim |

## Kurulum

### Backend

Backend'ı kurmak için `backend` dizinininde IntelliJ IDEA ile `AgileProjectApplication` class'ı üzerinden direkt sistemi başlatabilirsiniz
veya aynı dizin üzerinden `mvn clean compile` ile projeyi build edebilirsiniz.

### Frontend

Frontend'i kurmak için `frontend` klasörüne girdikten sonra `npm i` ve `npm run dev` komutlarını çalıştırarak sistemi başlatabilirsiniz.

### Database

Database için postgresql kullanılmaktadır, örnek olarak docker üzerinden database'nin başlatılması aşağıdaki gibidir.

NOT: Burada kullanılan değişkenler backend için ortam değişkeni niteliğindedir, lütfen `backend/.env` dosyası ile bu değişkenlerin
uyuştuğuna dikkat edin.

```bash
docker run --name agile-postgres \
            -e POSTGRES_USER=agile \
            -e POSTGRES_PASSWORD='agile123!' \
            -e POSTGRES_DB=agiledb \
            -p 5432:5432 \
            -d postgres:15
```

## Environment

Uygulamamızda backend ve fronend için iki farklı değişken ortamına ihtiyacımız vardır.

Bu değişken dosyaları iki projenin de kök dizininde bulunacak `.env` dosyalarıdır.

### Frontend

Backend serverimizin URL'sini girmemiz yeterli olacaktır.

#### Örnek

```.env
VITE_API_URL=http://127.0.0.1:8080
```

### Backend

Frontend uygulamızın URL'sini ve database bilgilerini girmemiz gerekmektedir.

`.env` dosyasına eklenen ortam değişkenleri aynı zamanda `AgileProjectApplication` class'ı üzerinden
sisteme eklenmelidir.

#### Örnek

```.env
FRONTEND_URL=http://127.0.0.1:5173
DB_HOST=localhost:5432
DB_DATABASE=agiledb
DB_USERNAME=agile
DB_PASSWORD=agile123!
```
