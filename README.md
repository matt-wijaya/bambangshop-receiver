# BambangShop Receiver App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a Rocket web framework skeleton that you can work with.

As this is an Observer Design Pattern tutorial repository, you need to implement a feature: `Notification`.
This feature will receive notifications of creation, promotion, and deletion of a product, when this receiver instance is subscribed to a certain product type.
The notification will be sent using HTTP POST request, so you need to make the receiver endpoint in this project.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Receiver" folder.

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    ROCKET_PORT=8001
    APP_INSTANCE_ROOT_URL=http://localhost:${ROCKET_PORT}
    APP_PUBLISHER_ROOT_URL=http://localhost:8000
    APP_INSTANCE_NAME=Safira Sudrajat
    ```
    Here are the details of each environment variable:
    | variable                | type   | description                                                     |
    |-------------------------|--------|-----------------------------------------------------------------|
    | ROCKET_PORT             | string | Port number that will be listened by this receiver instance.    |
    | APP_INSTANCE_ROOT_URL   | string | URL address where this receiver instance can be accessed.       |
    | APP_PUUBLISHER_ROOT_URL | string | URL address where the publisher instance can be accessed.       |
    | APP_INSTANCE_NAME       | string | Name of this receiver instance, will be shown on notifications. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)
3.  To simulate multiple instances of BambangShop Receiver (as the tutorial mandates you to do so),
    you can open new terminal, then edit `ROCKET_PORT` in `.env` file, then execute another `cargo run`.

    For example, if you want to run 3 (three) instances of BambangShop Receiver at port `8001`, `8002`, and `8003`, you can do these steps:
    -   Edit `ROCKET_PORT` in `.env` to `8001`, then execute `cargo run`.
    -   Open new terminal, edit `ROCKET_PORT` in `.env` to `8002`, then execute `cargo run`.
    -   Open another new terminal, edit `ROCKET_PORT` in `.env` to `8003`, then execute `cargo run`.

## Mandatory Checklists (Subscriber)
-   [ ] Clone https://gitlab.com/ichlaffterlalu/bambangshop-receiver to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [ ] Commit: `Create Notification model struct.`
    -   [ ] Commit: `Create SubscriberRequest model struct.`
    -   [ ] Commit: `Create Notification database and Notification repository struct skeleton.`
    -   [ ] Commit: `Implement add function in Notification repository.`
    -   [ ] Commit: `Implement list_all_as_string function in Notification repository.`
    -   [ ] Write answers of your learning module's "Reflection Subscriber-1" questions in this README.
-   **STAGE 3: Implement services and controllers**
    -   [ ] Commit: `Create Notification service struct skeleton.`
    -   [ ] Commit: `Implement subscribe function in Notification service.`
    -   [ ] Commit: `Implement subscribe function in Notification controller.`
    -   [ ] Commit: `Implement unsubscribe function in Notification service.`
    -   [ ] Commit: `Implement unsubscribe function in Notification controller.`
    -   [ ] Commit: `Implement receive_notification function in Notification service.`
    -   [ ] Commit: `Implement receive function in Notification controller.`
    -   [ ] Commit: `Implement list_messages function in Notification service.`
    -   [ ] Commit: `Implement list function in Notification controller.`
    -   [ ] Write answers of your learning module's "Reflection Subscriber-2" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Subscriber) Reflections

#### Reflection Subscriber-1
1) Menurut saya, RwLock<> digunakan karena aplikasi kita jauh lebih sering membaca data (melihat notifikasi) daripada menulis (menerima notifikasi baru). RwLock<> mengizinkan banyak thread membaca secara bersamaan tanpa saling tunggu. Jika pakai Mutex<>, semua proses (termasuk membaca) harus antre satu per satu, sehingga performa web akan menjadi sangat lambat.

2) lazy_static diperlukan karena di Rust, Vec dan DashMap butuh alokasi memori saat runtime, sehingga tidak bisa dijadikan variabel statis biasa yang butuh ukuran pasti di awal (compile-time). Berbeda dengan Java, Rust sangat ketat soal keamanan memori. Rust secara otomatis melarang kita mengubah variabel statis global secara langsung untuk mencegah terjadinya data race (bertabrakannya data) saat diakses banyak thread bersamaan.

#### Reflection Subscriber-2
1) Eksplorasi ke bagian lain seperti src/lib.rs sangat membantu untuk memahami bagaimana proyek ini terorganisir secara utuh. Di sana saya mempelajari bagaimana custom error handling dan Result didefinisikan agar bisa digunakan secara konsisten di seluruh modul, baik di controller maupun service. Selain itu, saya jadi lebih paham bagaimana Rust mengelola visibility antar modul sehingga fungsi-fungsi pendukung seperti compose_error_response bisa diakses oleh bagian program yang lain.

2) Menurut saya, Observer Pattern sangat mempermudah penambahan subscriber karena adanya pemisahan tanggung jawab yang jelas. Kita cukup meregister URL subscriber baru ke dalam DashMap, dan secara otomatis mereka akan menerima notifikasi tanpa kita perlu mengubah kode di sisi publisher. Namun, jika kita menjalankan lebih dari satu instance aplikasi utama (Main app), tantangannya akan meningkat karena setiap instance memiliki memory sendiri. Agar tetap mudah, kita akan membutuhkan penyimpanan eksternal seperti database supaya data subscriber bisa sinkron di semua instance.

3) Saya sudah mencoba meningkatkan dokumentasi pada koleksi Postman dengan menambahkan deskripsi yang jelas pada setiap request dan mengatur env untuk URL. Hal ini sangat membantu agar proses pengujian tidak perlu menulis ulang alamat IP secara manual. Selain itu, fitur Tests di Postman sangat berguna untuk memastikan secara otomatis bahwa response status yang diterima selalu sesuai (misalnya 201 Created), sehingga saya tidak perlu mengecek hasil respon satu per satu secara visual setiap kali melakukan perubahan kode.