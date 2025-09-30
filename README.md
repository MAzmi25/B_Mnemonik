<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu Teknik Mnemonik?", "id": "Teknik Mengingat Informasi." },
  { "en": "Apa Tujuan Utama Mnemonik?", "id": "Meningkatkan Daya Ingat." },
  { "en": "Bagaimana Cara Kerja Mnemonik?", "id": "Dengan Membuat Asosiasi." },
  { "en": "Mengapa Mnemonik Sangat Efektif?", "id": "Memanfaatkan Imajinasi Kreatif." },
  { "en": "Sebutkan Satu Jenis Mnemonik?", "id": "Teknik Akronim Sederhana." },
  { "en": "Apa Itu Metode Loci?", "id": "Teknik Istana Ingatan." },
  { "en": "Apa Prinsip Dasar Mnemonik?", "id": "Asosiasi Dan Imajinasi." },
  { "en": "Apakah Mnemonik Sulit Dipelajari?", "id": "Tidak, Cukup Mudah." },
  { "en": "Kapan Mnemonik Sebaiknya Digunakan?", "id": "Saat Menghafal Informasi." },
  { "en": "Siapa Yang Bisa Menggunakan Mnemonik?", "id": "Semua Orang Bisa." },
  { "en": "Apa Itu Teknik Akronim?", "id": "Singkatan Huruf Depan." },
  { "en": "Bagaimana Cara Membuat Akronim?", "id": "Ambil Huruf Awal." },
  { "en": "Apa Contoh Akronim Populer?", "id": "Contohnya Adalah NASA." },
  { "en": "Apa Itu Teknik Akrostik?", "id": "Membuat Kalimat Unik." },
  { "en": "Bagaimana Cara Kerja Akrostik?", "id": "Gunakan Huruf Awal." },
  { "en": "Apa Itu Teknik Chunking?", "id": "Mengelompokkan Informasi Terkait." },
  { "en": "Mengapa Chunking Sangat Membantu?", "id": "Memudahkan Pengelolaan Memori." },
  { "en": "Bagaimana Chunking Nomor Telepon?", "id": "Bagi Menjadi Bagian." },
  { "en": "Apakah Visualisasi Itu Penting?", "id": "Sangat Penting Sekali." },
  { "en": "Bagaimana Membuat Gambaran Mental?", "id": "Bayangkan Secara Jelas." },
  { "en": "Apakah Emosi Membantu Ingatan?", "id": "Ya, Sangat Membantu." },
  { "en": "Mengapa Cerita Membantu Mengingat?", "id": "Karena Memiliki Alur." },
  { "en": "Apa Langkah Pertama Metode Loci?", "id": "Pilih Lokasi Familiar." },
  { "en": "Lokasi Apa Untuk Metode Loci?", "id": "Rumah Atau Sekolah." },
  { "en": "Bagaimana Menempatkan Item Di Loci?", "id": "Letakkan Secara Berurutan." },
  { "en": "Apa Itu Sistem Pasak (Peg System)?", "id": "Mengaitkan Angka Kata." },
  { "en": "Bagaimana Cara Kerja Sistem Pasak?", "id": "Gunakan Kata Pengingat." },
  { "en": "Sebutkan Contoh Kata Pasak?", "id": "Satu Adalah Paku." },
  { "en": "Apakah Rima Membantu Ingatan?", "id": "Ya, Sangat Membantu." },
  { "en": "Bagaimana Lagu Membantu Mengingat?", "id": "Melalui Irama Melodi." },
  { "en": "Apa Manfaat Latihan Rutin?", "id": "Memperkuat Koneksi Memori." },
  { "en": "Seberapa Sering Harus Berlatih?", "id": "Setiap Hari Konsisten." },
  { "en": "Bisakah Mnemonik Untuk Nama?", "id": "Sangat Bisa Sekali." },
  { "en": "Bagaimana Mengingat Nama Orang?", "id": "Asosiasikan Dengan Ciri." },
  { "en": "Bisakah Mnemonik Untuk Angka?", "id": "Ya, Sangat Bisa." },
  { "en": "Sebutkan Teknik Mnemonik Angka?", "id": "Sistem Mayor Populer." },
  { "en": "Bagaimana Cara Mengingat Tanggal?", "id": "Buat Cerita Unik." },
  { "en": "Apakah Kreativitas Itu Diperlukan?", "id": "Sangat Diperlukan Sekali." },
  { "en": "Mengapa Imajinasi Harus Liar?", "id": "Agar Mudah Diingat." },
  { "en": "Apa Itu Peta Pikiran (Mind Map)?", "id": "Diagram Visual Informasi." },
  { "en": "Bagaimana Peta Pikiran Membantu?", "id": "Mengatur Informasi Logis." },
  { "en": "Elemen Apa Di Peta Pikiran?", "id": "Kata Kunci, Gambar." },
  { "en": "Apa Peran Asosiasi Kunci?", "id": "Menghubungkan Dua Konsep." },
  { "en": "Bagaimana Membuat Asosiasi Kuat?", "id": "Gunakan Hal Konyol." },
  { "en": "Apa Itu Jembatan Keledai?", "id": "Sama Seperti Akrostik." },
  { "en": "Apakah Mnemonik Sama Untuk Semua?", "id": "Tidak, Sangat Personal." },
  { "en": "Haruskah Mnemonik Dibagikan?", "id": "Tidak Selalu Perlu." },
  { "en": "Apa Kesalahan Umum Pemula?", "id": "Terlalu Rumit Berpikir." },
  { "en": "Bagaimana Mengatasi Kesalahan Tersebut?", "id": "Mulai Dari Sederhana." },
  { "en": "Bisakah Mnemonik Untuk Bahasa Asing?", "id": "Ya, Sangat Efektif." },
  { "en": "Bagaimana Cara Mengingat Kosakata?", "id": "Gunakan Kata Kunci." },
  { "en": "Apakah Warna Membantu Mengingat?", "id": "Ya, Stimulasi Visual." },
  { "en": "Alat Apa Yang Bisa Digunakan?", "id": "Kartu Flash, Aplikasi." },
  { "en": "Apa Manfaat Jangka Panjangnya?", "id": "Meningkatkan Kapasitas Otak." },
  { "en": "Bisakah Mnemonik Melatih Otak?", "id": "Ya, Tentu Saja." },
  { "en": "Apakah Tidur Cukup Penting?", "id": "Sangat Penting Sekali." },
  { "en": "Mengapa Tidur Sangat Penting?", "id": "Mengkonsolidasi Ingatan Baru." },
  { "en": "Apa Makanan Untuk Daya Ingat?", "id": "Alpukat Dan Blueberry." },
  { "en": "Apakah Olahraga Turut Membantu?", "id": "Ya, Meningkatkan Oksigen." },
  { "en": "Faktor Apa Melemahkan Ingatan?", "id": "Stres Dan Kelelahan." },
  { "en": "Bagaimana Mengelola Stres Belajar?", "id": "Dengan Istirahat Cukup." },
  { "en": "Apa Itu Teknik Pengulangan Berjarak?", "id": "Mengulang Dengan Interval." },
  { "en": "Mengapa Teknik Ini Sangat Efektif?", "id": "Melawan Kurva Lupa." },
  { "en": "Bagaimana Cara Memulai Pengulangan?", "id": "Ulangi Setelah Sejam." },
  { "en": "Apa Kunci Konsistensi Mnemonik?", "id": "Latihan Terus Menerus." },
  { "en": "Berapa Lama Belajar Satu Sesi?", "id": "Dua Puluh Menit." },
  { "en": "Apakah Perlu Istirahat Belajar?", "id": "Sangat Perlu Diambil." },
  { "en": "Bagaimana Cara Mengingat Rumus?", "id": "Buat Cerita Lucu." },
  { "en": "Bisakah Mnemonik Untuk Sejarah?", "id": "Sangat Cocok Sekali." },
  { "en": "Bagaimana Mengingat Urutan Peristiwa?", "id": "Gunakan Metode Loci." },
  { "en": "Apakah Musik Klasik Membantu?", "id": "Beberapa Orang Merasa." },
  { "en": "Apa Yang Harus Dihindari?", "id": "Belajar Terlalu Lama." },
  { "en": "Bagaimana Mengukur Kemajuan Belajar?", "id": "Tes Diri Sendiri." },
  { "en": "Apakah Mnemonik Menggantikan Pemahaman?", "id": "Tidak, Hanya Membantu." },
  { "en": "Apa Langkah Pertama Belajar?", "id": "Pahami Materi Dasarnya." },
  { "en": "Bagaimana Cara Fokus Saat Belajar?", "id": "Singkirkan Semua Gangguan." },
  { "en": "Lingkungan Belajar Ideal Seperti Apa?", "id": "Tenang Dan Nyaman." },
  { "en": "Apa Itu Istana Memori (Memory Palace)?", "id": "Sama Seperti Loci." },
  { "en": "Haruskah Gambarannya Detail Sekali?", "id": "Cukup Jelas Saja." },
  { "en": "Apakah Gerakan Fisik Membantu?", "id": "Ya, Menguatkan Asosiasi." },
  { "en": "Contoh Gerakan Fisik Apa?", "id": "Menulis Di Udara." },
  { "en": "Apa Perbedaan Hafalan Biasa?", "id": "Mnemonik Lebih Kreatif." },
  { "en": "Mana Yang Lebih Baik?", "id": "Mnemonik Untuk Jangka Panjang." },
  { "en": "Bagaimana Jika Mnemonik Lupa?", "id": "Tinjau Kembali Asosiasinya." },
  { "en": "Apakah Normal Untuk Lupa?", "id": "Ya, Sangat Normal." },
  { "en": "Bagaimana Menggabungkan Beberapa Teknik?", "id": "Gunakan Sesuai Kebutuhan." },
  { "en": "Mnemonik Terbaik Untuk Visual?", "id": "Metode Loci Pastinya." },
  { "en": "Mnemonik Terbaik Untuk Auditorial?", "id": "Rima Dan Lagu." },
  { "en": "Apakah Kelompok Belajar Membantu?", "id": "Ya, Bisa Saling Menguji." },
  { "en": "Bagaimana Mengajarkan Mnemonik Ke Teman?", "id": "Berikan Contoh Sederhana." },
  { "en": "Apa Sumber Belajar Mnemonik?", "id": "Buku Dan Internet." },
  { "en": "Apakah Usia Mempengaruhi Kemampuan?", "id": "Tidak Terlalu Signifikan." },
  { "en": "Anak-Anak Bisakah Menggunakannya?", "id": "Ya, Sangat Bisa." },
  { "en": "Bagaimana Mnemonik Membantu Lansia?", "id": "Menjaga Fungsi Kognitif." },
  { "en": "Apa Motivasi Utama Latihan?", "id": "Keinginan Mengingat Lebih." },
  { "en": "Apakah Ada Batasan Mnemonik?", "id": "Bukan Untuk Pemahaman." },
  { "en": "Teknik Apa Paling Serbaguna?", "id": "Metode Loci Terbukti." },
  { "en": "Bagaimana Membuatnya Jadi Kebiasaan?", "id": "Lakukan Setiap Hari." },
  { "en": "Apa Itu Sistem Mayor (Major System)?", "id": "Mengubah Angka Menjadi Kata." },
  { "en": "Bagaimana Cara Kerja Sistem Mayor?", "id": "Angka Menjadi Huruf Konsonan." },
  { "en": "Angka Satu Di Sistem Mayor?", "id": "Huruf T Atau D." },
  { "en": "Angka Dua Di Sistem Mayor?", "id": "Huruf N Saja." },
  { "en": "Mengapa Sistem Mayor Sangat Kuat?", "id": "Karena Menggunakan Kata." },
  { "en": "Apa Itu Teknik Rantai (Link System)?", "id": "Menghubungkan Item Berurutan." },
  { "en": "Bagaimana Cara Kerja Teknik Rantai?", "id": "Visualisasikan Item Berinteraksi." },
  { "en": "Apa Kunci Sukses Teknik Rantai?", "id": "Cerita Yang Aneh." },
  { "en": "Rute Loci Harus Bagaimana?", "id": "Harus Sangat Familiar." },
  { "en": "Bisakah Rute Loci Searah?", "id": "Ya, Sebaiknya Begitu." },
  { "en": "Bagaimana Menghindari Gambar Yang Kabur?", "id": "Gunakan Aksi Berlebihan." },
  { "en": "Apa Itu 'Ghost Image' Loci?", "id": "Bayangan Item Sebelumnya." },
  { "en": "Bagaimana Cara Mengatasinya?", "id": "Gunakan Rute Berbeda." },
  { "en": "Apakah Indra Lain Membantu?", "id": "Ya, Suara Dan Bau." },
  { "en": "Bagaimana Menggunakan Suara Dalam Mnemonik?", "id": "Bayangkan Bunyi Spesifik." },
  { "en": "Bagaimana Menggunakan Bau Dalam Mnemonik?", "id": "Imajinasikan Aroma Khas." },
  { "en": "Apa Itu Memori Jangka Pendek?", "id": "Penyimpanan Informasi Sementara." },
  { "en": "Apa Itu Memori Jangka Panjang?", "id": "Penyimpanan Informasi Permanen." },
  { "en": "Bagaimana Mnemonik Membantu Transfer Memori?", "id": "Menciptakan Jejak Kuat." },
  { "en": "Apa Itu Kurva Lupa Ebbinghaus?", "id": "Penurunan Ingatan Seiring Waktu." },
  { "en": "Bagaimana Melawan Kurva Lupa?", "id": "Dengan Pengulangan Berjarak." },
  { "en": "Apa Interval Pengulangan Yang Baik?", "id": "Satu, Tiga, Tujuh Hari." },
  { "en": "Mnemonik Untuk Mengingat Pidato?", "id": "Gunakan Metode Loci." },
  { "en": "Bagaimana Mengingat Poin Utama Pidato?", "id": "Tempatkan Poin Di Lokasi." },
  { "en": "Bagaimana Mengingat Konsep Abstrak?", "id": "Ubah Menjadi Simbol." },
  { "en": "Contoh Simbol Untuk Konsep Abstrak?", "id": "Keadilan Menjadi Timbangan." },
  { "en": "Bagaimana Jika Asosiasi Lemah?", "id": "Buat Lebih Aneh Lagi." },
  { "en": "Bisakah Satu Lokasi Loci Dipakai Ulang?", "id": "Bisa, Tapi Hati-Hati." },
  { "en": "Apa Risiko Terlalu Banyak Mnemonik?", "id": "Bisa Menjadi Sangat Bingung." },
  { "en": "Teknik Mnemonik Mana Paling Baik?", "id": "Tergantung Kebutuhan Pribadi." },
  { "en": "Apa Itu Sistem Bentuk Angka?", "id": "Angka Mirip Benda." },
  { "en": "Berikan Contoh Sistem Bentuk Angka?", "id": "Dua Mirip Angsa." },
  { "en": "Apakah Humor Penting Dalam Mnemonik?", "id": "Ya, Sangat Membantu." },
  { "en": "Mengapa Humor Membuatnya Mudah Diingat?", "id": "Karena Memicu Emosi." },
  { "en": "Bagaimana Mengingat Daftar Belanja?", "id": "Gunakan Teknik Rantai." },
  { "en": "Apakah Perlu Menuliskan Mnemonik?", "id": "Awalnya Sangat Membantu." },
  { "en": "Bagaimana Mengingat Arah Jalan?", "id": "Gunakan Penanda Visual." },
  { "en": "Apa Itu Memori Otot (Muscle Memory)?", "id": "Ingatan Prosedural Fisik." },
  { "en": "Bisakah Mnemonik Melatih Memori Otot?", "id": "Tidak Secara Langsung." },
  { "en": "Bagaimana Mnemonik Membantu Pelajar Medis?", "id": "Mengingat Istilah Anatomi." },
  { "en": "Bagaimana Mnemonik Membantu Pelajar Hukum?", "id": "Mengingat Pasal Undang-Undang." },
  { "en": "Apa Peran Konteks Dalam Mengingat?", "id": "Memberikan Makna Lebih." },
  { "en": "Bagaimana Menciptakan Konteks Untuk Informasi?", "id": "Hubungkan Dengan Pengetahuan Lama." },
  { "en": "Apakah Berbicara Keras Membantu?", "id": "Ya, Memperkuat Jejak." },
  { "en": "Teknik Apa Untuk Mengingat Wajah?", "id": "Perhatikan Fitur Unik." },
  { "en": "Apa Hubungan Fokus Dan Memori?", "id": "Fokus Adalah Kunci." },
  { "en": "Bagaimana Meningkatkan Fokus Saat Belajar?", "id": "Hindari Multitasking Berlebihan." },
  { "en": "Apa Itu Efek Von Restorff?", "id": "Item Unik Mudah Diingat." },
  { "en": "Bagaimana Menerapkan Efek Von Restorff?", "id": "Buat Satu Item Berbeda." },
  { "en": "Apakah Musik Mengganggu Proses Belajar?", "id": "Tergantung Jenis Musiknya." },
  { "en": "Musik Apa Yang Biasanya Dianjurkan?", "id": "Musik Klasik Instrumental." },
  { "en": "Apa Itu Memori Eidetik (Eidetic Memory)?", "id": "Ingatan Fotografis Sempurna." },
  { "en": "Apakah Memori Eidetik Bisa Dilatih?", "id": "Sangat Jarang Sekali." },
  { "en": "Mnemonik Apa Yang Paling Cepat Dibuat?", "id": "Teknik Rantai Sederhana." },
  { "en": "Mnemonik Apa Yang Paling Kuat?", "id": "Metode Loci Terbukti." },
  { "en": "Haruskah Mnemonik Masuk Akal?", "id": "Tidak, Yang Aneh Lebih Baik." },
  { "en": "Bagaimana Mengingat Ejaan Kata Sulit?", "id": "Buat Cerita Dari Huruf." },
  { "en": "Apa Itu Efek Spasi (Spacing Effect)?", "id": "Belajar Dengan Jeda." },
  { "en": "Mengapa Belajar Maraton Tidak Efektif?", "id": "Otak Menjadi Lelah." },
  { "en": "Apakah Menggambar Membantu Proses Mengingat?", "id": "Ya, Memperkuat Visualisasi." },
  { "en": "Bagaimana Jika Saya Tidak Kreatif?", "id": "Kreativitas Bisa Dilatih." },
  { "en": "Apa Langkah Pertama Melatih Kreativitas?", "id": "Jangan Takut Salah." },
  { "en": "Bisakah Mnemonik Untuk Mengingat Mimpi?", "id": "Bisa, Segera Catat." },
  { "en": "Apa Yang Dimaksud Interferensi Memori?", "id": "Ingatan Lama Mengganggu Baru." },
  { "en": "Bagaimana Cara Mengurangi Interferensi?", "id": "Fokus Pada Satu Topik." },
  { "en": "Apa Itu 'Overlearning' Dalam Memori?", "id": "Terus Berlatih Meski Hafal." },
  { "en": "Apa Manfaat Dari 'Overlearning'?", "id": "Membuat Ingatan Otomatis." },
  { "en": "Bagaimana Mengingat Informasi Yang Mirip?", "id": "Fokus Pada Perbedaannya." },
  { "en": "Apakah Diet Mempengaruhi Daya Ingat?", "id": "Ya, Nutrisi Otak." },
  { "en": "Zat Gizi Apa Paling Penting?", "id": "Omega-3, Antioksidan, Vitamin." },
  { "en": "Apakah Kafein Membantu Daya Ingat?", "id": "Meningkatkan Kewaspadaan Sesaat." },
  { "en": "Berapa Banyak Item Dalam Satu Loci?", "id": "Satu Item Per Lokasi." },
  { "en": "Bisakah Mnemonik Diterapkan Dalam Pekerjaan?", "id": "Sangat Bisa Diterapkan." },
  { "en": "Bagaimana Mengingat Nama Klien Penting?", "id": "Gunakan Asosiasi Wajah." },
  { "en": "Teknik Apa Untuk Belajar Cepat?", "id": "Kombinasi Beberapa Teknik." },
  { "en": "Apakah Mengunyah Permen Karet Membantu?", "id": "Beberapa Penelitian Menunjukkan." },
  { "en": "Bagaimana Tetap Termotivasi Untuk Berlatih?", "id": "Lihat Kemajuan Diri." },
  { "en": "Apa Itu Memori Prospektif?", "id": "Mengingat Untuk Masa Depan." },
  { "en": "Bagaimana Melatih Memori Prospektif?", "id": "Gunakan Penanda Mental." },
  { "en": "Apakah Dehidrasi Mempengaruhi Ingatan?", "id": "Ya, Sangat Mempengaruhi." },
  { "en": "Berapa Lama Waktu Pembentukan Kebiasaan?", "id": "Sekitar Dua Puluh Satu Hari." },
  { "en": "Bagaimana Jika Saya Gagal Mengingat?", "id": "Jangan Menyerah, Coba Lagi." },
  { "en": "Apakah Ada Aplikasi Mnemonik?", "id": "Ya, Ada Banyak." },
  { "en": "Bagaimana Aplikasi Tersebut Bisa Membantu?", "id": "Dengan Pengulangan Berjarak." },
  { "en": "Apa Nama Lain Sistem Pasak?", "id": "Sistem Tambatan Memori." },
  { "en": "Apakah Mnemonik Selalu Berbentuk Visual?", "id": "Tidak, Bisa Juga Auditori." },
  { "en": "Bagaimana Cara Mengingat Struktur Tulisan?", "id": "Gunakan Kerangka Peta Pikiran." },
  { "en": "Apa Perbedaan Loci Dan Rantai?", "id": "Loci Pakai Lokasi." },
  { "en": "Teknik Mana Cocok Untuk Pemula?", "id": "Akronim Dan Akrostik." },
  { "en": "Bagaimana Cara Menguji Ingatan Mnemonik?", "id": "Coba Ingat Tanpa Melihat." },
  { "en": "Apa Dampak Positif Latihan Memori?", "id": "Meningkatkan Kepercayaan Diri." },
  { "en": "Bisakah Mengingat Seluruh Isi Buku?", "id": "Mungkin, Dengan Latihan Ekstrem." },
  { "en": "Siapa Juara Memori Dunia Terkenal?", "id": "Dominic O'Brien." },
  { "en": "Apa Yang Bisa Dipelajari Darinya?", "id": "Konsistensi Adalah Segalanya." },
  { "en": "Apakah Mnemonik Bisa Mencegah Demensia?", "id": "Mungkin Bisa Memperlambat." },
  { "en": "Apa Langkah Terakhir Setelah Menghafal?", "id": "Tinjau Dan Ulangi." },
  { "en": "Apa Itu Sistem PAO (Person-Action-Object)?", "id": "Sistem Orang-Aksi-Objek." },
  { "en": "Untuk Apa Sistem PAO Digunakan?", "id": "Menghafal Rangkaian Angka." },
  { "en": "Bagaimana Cara Kerja Sistem PAO?", "id": "Angka Menjadi Sebuah Cerita." },
  { "en": "Berapa Digit Angka Satu Gambar PAO?", "id": "Enam Digit Angka." },
  { "en": "Apakah Perlu Membuat Daftar PAO?", "id": "Ya, Sangat Dianjurkan." },
  { "en": "Apa Itu Neuroplastisitas Otak Manusia?", "id": "Kemampuan Otak Berubah." },
  { "en": "Bagaimana Latihan Memori Mempengaruhi Otak?", "id": "Memperkuat Koneksi Saraf." },
  { "en": "Apa Itu BDNF (Brain-Derived Neurotrophic Factor)?", "id": "Protein Pertumbuhan Saraf." },
  { "en": "Aktivitas Apa Meningkatkan Kadar BDNF?", "id": "Olahraga Kardio Teratur." },
  { "en": "Bagaimana Meditasi Membantu Daya Ingat?", "id": "Meningkatkan Kemampuan Fokus." },
  { "en": "Apa Itu 'State-Dependent Memory'?", "id": "Ingatan Terikat Kondisi." },
  { "en": "Berikan Contoh 'State-Dependent Memory'?", "id": "Belajar Sambil Minum Kopi." },
  { "en": "Bagaimana Mengingat Informasi Non-Sekuensial?", "id": "Gunakan Peta Pikiran." },
  { "en": "Bagaimana Cara Mengupdate Istana Memori?", "id": "Ganti Item Secara Mental." },
  { "en": "Apakah Lupa Itu Selalu Buruk?", "id": "Tidak, Itu Fungsi Otak." },
  { "en": "Mengapa Lupa Itu Sebenarnya Penting?", "id": "Membersihkan Informasi Tidak Perlu." },
  { "en": "Apa Itu Efek Pengujian (Testing Effect)?", "id": "Menguji Diri Sendiri." },
  { "en": "Mengapa Menguji Diri Sangat Efektif?", "id": "Memperkuat Proses Pengambilan." },
  { "en": "Makanan Apa Yang Meningkatkan Asetilkolin?", "id": "Kuning Telur, Daging." },
  { "en": "Apa Fungsi Neurotransmitter Asetilkolin?", "id": "Penting Untuk Belajar." },
  { "en": "Bagaimana Mengatasi Hambatan Mental Belajar?", "id": "Ubah Pola Pikir." },
  { "en": "Apakah Rasa Ingin Tahu Membantu?", "id": "Ya, Meningkatkan Retensi." },
  { "en": "Bagaimana Cara Meningkatkan Rasa Ingin Tahu?", "id": "Ajukan Banyak Pertanyaan." },
  { "en": "Apa Itu Memori Semantik Manusia?", "id": "Ingatan Fakta Umum." },
  { "en": "Apa Itu Memori Episodik Manusia?", "id": "Ingatan Pengalaman Pribadi." },
  { "en": "Mnemonik Membantu Jenis Memori Apa?", "id": "Keduanya, Semantik Episodik." },
  { "en": "Apa Kelemahan Utama Teknik Rantai?", "id": "Satu Link Lupa." },
  { "en": "Bagaimana Mengatasi Kelemahan Teknik Rantai?", "id": "Buat Cerita Pendek." },
  { "en": "Bisakah Mnemonik Digabung Dengan Catatan?", "id": "Ya, Sangat Dianjurkan." },
  { "en": "Bagaimana Cara Menggabungkannya Dengan Catatan?", "id": "Gunakan Simbol Atau Gambar." },
  { "en": "Apa Itu Efek Generasi (Generation Effect)?", "id": "Membuat Informasi Sendiri." },
  { "en": "Mana Lebih Baik, Membaca Atau Merangkum?", "id": "Merangkum Jauh Lebih Baik." },
  { "en": "Apakah Lingkungan Fisik Mempengaruhi Belajar?", "id": "Ya, Sangat Berpengaruh." },
  { "en": "Bagaimana Cahaya Mempengaruhi Kemampuan Belajar?", "id": "Cahaya Cukup Penting." },
  { "en": "Apakah Belajar Sambil Berdiri Efektif?", "id": "Bisa Meningkatkan Fokus." },
  { "en": "Berapa Banyak Item Baru Per Hari?", "id": "Jangan Terlalu Banyak." },
  { "en": "Apa Tanda-Tanda Kelelahan Mental?", "id": "Sulit Berkonsentrasi Penuh." },
  { "en": "Bagaimana Cara Cepat Istirahat Mental?", "id": "Lihat Pemandangan Hijau." },
  { "en": "Apa Itu Teknik Feynman Untuk Belajar?", "id": "Ajarkan Konsep Ke Orang." },
  { "en": "Mengapa Teknik Feynman Sangat Ampuh?", "id": "Menyederhanakan Konsep Kompleks." },
  { "en": "Apa Peran Oksigen Bagi Otak?", "id": "Sebagai Bahan Bakar." },
  { "en": "Bagaimana Meningkatkan Oksigen Ke Otak?", "id": "Dengan Latihan Pernapasan." },
  { "en": "Apa Hubungan Antara Hidrasi Dan Memori?", "id": "Dehidrasi Menurunkan Fungsi." },
  { "en": "Vitamin Apa Yang Baik Untuk Otak?", "id": "Vitamin B Kompleks." },
  { "en": "Apakah Gula Buruk Untuk Ingatan?", "id": "Konsumsi Berlebihan Buruk." },
  { "en": "Bagaimana Mengingat Kutipan Atau Puisi?", "id": "Pecah Menjadi Baris." },
  { "en": "Apakah Mengajar Orang Lain Membantu?", "id": "Ya, Sangat Membantu." },
  { "en": "Bagaimana Mengingat Nama Dan Wajah?", "id": "Ulangi Nama Mereka." },
  { "en": "Apa Itu 'Action-Based Mnemonics'?", "id": "Menggunakan Gerakan Fisik." },
  { "en": "Berikan Contoh 'Action-Based Mnemonics'?", "id": "Gerakan Tangan, Anggukan." },
  { "en": "Seberapa Cepat Bisa Melihat Hasilnya?", "id": "Dalam Beberapa Hari." },
  { "en": "Apakah Stres Kronis Merusak Memori?", "id": "Ya, Merusak Sel Otak." },
  { "en": "Bagaimana Musik Mempengaruhi Suasana Belajar?", "id": "Bisa Membuat Rileks." },
  { "en": "Apa Itu 'Primacy Effect' Dalam Memori?", "id": "Mengingat Item Pertama." },
  { "en": "Apa Itu 'Recency Effect' Dalam Memori?", "id": "Mengingat Item Terakhir." },
  { "en": "Bagaimana Memanfaatkan Kedua Efek Tersebut?", "id": "Fokus Pada Awal Akhir." },
  { "en": "Bisakah Menggunakan Lokasi Fiksi?", "id": "Ya, Jika Sangat Familiar." },
  { "en": "Contoh Lokasi Fiksi Untuk Loci?", "id": "Rumah Di Video Game." },
  { "en": "Apa Kesulitan Menggunakan Lokasi Fiksi?", "id": "Terkadang Kurang Detail." },
  { "en": "Bagaimana Cara Mengingat Urutan Kartu?", "id": "Gunakan Sistem PAO." },
  { "en": "Apakah Mnemonik Dianggap Curang?", "id": "Tidak, Itu Alat Belajar." },
  { "en": "Bagaimana Cara Memilih Teknik Tepat?", "id": "Sesuaikan Dengan Materi." },
  { "en": "Teknik Apa Untuk Informasi Visual?", "id": "Peta Pikiran Sempurna." },
  { "en": "Teknik Apa Untuk Daftar Berurutan?", "id": "Metode Loci, Rantai." },
  { "en": "Apakah Mnemonik Butuh Bakat Khusus?", "id": "Tidak, Hanya Latihan." },
  { "en": "Bagaimana Jika Mnemonik Terasa Aneh?", "id": "Justru Itu Bagus." },
  { "en": "Bisakah Membuat Istana Memori Bertingkat?", "id": "Ya, Tentu Saja." },
  { "en": "Apa Keuntungan Istana Memori Bertingkat?", "id": "Kapasitas Jauh Lebih Besar." },
  { "en": "Bagaimana Mengingat Bahasa Pemrograman Komputer?", "id": "Asosiasikan Sintaks Dengan Gambar." },
  { "en": "Apakah Penting Meninjau Mnemonik?", "id": "Sangat Penting Sekali." },
  { "en": "Kapan Waktu Terbaik Meninjau Materi?", "id": "Sebelum Tidur Malam." },
  { "en": "Mengapa Sebelum Tidur Waktu Terbaik?", "id": "Memori Diproses Saat Tidur." },
  { "en": "Apa Itu 'Retrieval Practice'?", "id": "Sama Seperti Efek Pengujian." },
  { "en": "Bagaimana Melakukan 'Retrieval Practice'?", "id": "Tutup Buku, Coba Ingat." },
  { "en": "Apakah Antioksidan Baik Untuk Otak?", "id": "Ya, Melindungi Sel Otak." },
  { "en": "Buah Apa Kaya Akan Antioksidan?", "id": "Buah Berry, Anggur." },
  { "en": "Bagaimana Cara Mengingat Konstelasi Bintang?", "id": "Hubungkan Bintang Jadi Gambar." },
  { "en": "Apakah Tertawa Membantu Mengingat Sesuatu?", "id": "Ya, Mengurangi Hormon Stres." },
  { "en": "Apa Itu Chunking Hierarkis?", "id": "Membuat Kategori Bertingkat." },
  { "en": "Bagaimana Cara Membuat Latihan Menyenangkan?", "id": "Ubah Menjadi Permainan." },
  { "en": "Apakah Ada Batas Kapasitas Memori?", "id": "Secara Teoretis Tidak Terbatas." },
  { "en": "Bagaimana Mengingat Informasi Yang Membosankan?", "id": "Jadikan Itu Konyol." },
  { "en": "Apakah Menggambar Simbol Membantu?", "id": "Ya, Itu Bentuk Mnemonik." },
  { "en": "Bagaimana Cara Mengingat Kode Morse?", "id": "Asosiasikan Dengan Kata." },
  { "en": "Apa Itu 'Self-Referencing Effect'?", "id": "Hubungkan Dengan Diri Sendiri." },
  { "en": "Mengapa Efek Ini Sangat Kuat?", "id": "Karena Paling Relevan." },
  { "en": "Bisakah Mnemonik Membantu Orang Disleksia?", "id": "Ya, Sangat Bisa." },
  { "en": "Teknik Apa Cocok Untuk Disleksia?", "id": "Teknik Berbasis Visual." },
  { "en": "Bagaimana Mengingat Bendera Negara Dunia?", "id": "Cari Fitur Unik." },
  { "en": "Apakah Ada Kompetisi Memori Resmi?", "id": "Ya, Kejuaraan Memori Dunia." },
  { "en": "Apa Tujuan Utama Kompetisi Tersebut?", "id": "Mempromosikan Latihan Mental." },
  { "en": "Bagaimana Cara Mulai Belajar Hari Ini?", "id": "Pilih Satu Teknik." },
  { "en": "Teknik Apa Yang Harus Dipilih Dahulu?", "id": "Teknik Akronim Termudah." },
  { "en": "Apa Kunci Utama Keberhasilan Jangka Panjang?", "id": "Jadikan Sebagai Kebiasaan." },
  { "en": "Haruskah Saya Percaya Prosesnya?", "id": "Ya, Percaya Sepenuhnya." },
  { "en": "Apa Itu Metakognisi Dalam Belajar?", "id": "Memikirkan Cara Belajar." },
  { "en": "Bagaimana Metakognisi Meningkatkan Ingatan?", "id": "Dengan Strategi Efektif." },
  { "en": "Apa Beda Ingat Dan Kenal?", "id": "Recall Melawan Recognition." },
  { "en": "Mnemonik Melatih Ingat Atau Kenal?", "id": "Melatih Proses Ingat." },
  { "en": "Apa Itu 'Elaborative Encoding'?", "id": "Menghubungkan Informasi Baru." },
  { "en": "Mengapa 'Elaborative Encoding' Sangat Penting?", "id": "Menciptakan Jaringan Memori." },
  { "en": "Apa Beda Dengan Hafalan Rote?", "id": "Hafalan Rote Dangkal." },
  { "en": "Kapan Memori Dikonsolidasi Saat Tidur?", "id": "Saat Fase Tidur Lelap." },
  { "en": "Apa Peran Tidur REM Untuk Memori?", "id": "Memproses Memori Emosional." },
  { "en": "Apa Itu Teknik Interleaving?", "id": "Belajar Topik Berbeda." },
  { "en": "Apa Manfaat Dari Teknik Interleaving?", "id": "Meningkatkan Pemahaman Jangka Panjang." },
  { "en": "Bagaimana Mengingat Nada Musik?", "id": "Gunakan Akrostik Notasi." },
  { "en": "Berikan Contoh Akrostik Nada Musik?", "id": "Good Boys Do Fine." },
  { "en": "Bagaimana Mengingat Tabel Periodik Kimia?", "id": "Buat Cerita Unsur." },
  { "en": "Bagaimana Mengingat Ibukota Negara?", "id": "Asosiasikan Dengan Gambar." },
  { "en": "Bagaimana Mengingat Informasi Yang Serupa?", "id": "Perbesar Perbedaan Kecil." },
  { "en": "Apa Jika Istana Memori Penuh?", "id": "Buat Istana Memori Baru." },
  { "en": "Bisakah Punya Banyak Istana Memori?", "id": "Ya, Tidak Terbatas." },
  { "en": "Apa Itu Latihan Pengambilan (Retrieval)?", "id": "Proses Aktif Mengingat." },
  { "en": "Aplikasi Digital Vs Mnemonik Mental?", "id": "Mnemonik Melatih Otak." },
  { "en": "Apa Itu Efek Konteks (Context Effect)?", "id": "Lingkungan Membantu Mengingat." },
  { "en": "Bagaimana Menggunakan Efek Konteks?", "id": "Belajar Di Ruang Ujian." },
  { "en": "Apa Fenomena 'Tip-Of-The-Tongue'?", "id": "Merasa Tahu Tapi Lupa." },
  { "en": "Bagaimana Mnemonik Mencegah Fenomena Itu?", "id": "Memberikan Jalan Pengambilan." },
  { "en": "Apakah Aroma Tertentu Memicu Ingatan?", "id": "Ya, Sangat Kuat." },
  { "en": "Mengapa Aroma Sangat Kuat Sekali?", "id": "Terhubung Langsung Ke Otak." },
  { "en": "Apa Itu 'Dual Coding Theory'?", "id": "Menggunakan Teks Dan Gambar." },
  { "en": "Bagaimana Menerapkan 'Dual Coding Theory'?", "id": "Catat Dengan Peta Pikiran." },
  { "en": "Bagaimana Mengingat Alfabet Fonetik NATO?", "id": "Gunakan Cerita Atau Lagu." },
  { "en": "Apa Manfaat Mengingat Alfabet Fonetik?", "id": "Komunikasi Jelas Terdengar." },
  { "en": "Bisakah Mnemonik Untuk Mengingat Password?", "id": "Bisa, Tapi Hati-Hati." },
  { "en": "Bagaimana Cara Aman Menggunakannya?", "id": "Gunakan Pola Atau Aturan." },
  { "en": "Apa Itu 'Method Of Story'?", "id": "Sama Seperti Teknik Rantai." },
  { "en": "Elemen Apa Yang Membuat Cerita Bagus?", "id": "Aksi, Emosi, Humor." },
  { "en": "Bagaimana Cara Mengingat Struktur Atom?", "id": "Visualisasikan Seperti Tata Surya." },
  { "en": "Apa Kendala Utama Latihan Memori?", "id": "Kurangnya Konsistensi Latihan." },
  { "en": "Bagaimana Membangun Disiplin Diri?", "id": "Mulai Dari Hal Kecil." },
  { "en": "Apakah Mengunyah Dapat Meningkatkan Memori?", "id": "Meningkatkan Aliran Darah." },
  { "en": "Apa Makanan Ringan Terbaik Untuk Otak?", "id": "Kacang Kenari, Almond." },
  { "en": "Apa Itu Memori Implisit Manusia?", "id": "Ingatan Tanpa Sadar." },
  { "en": "Berikan Contoh Memori Implisit?", "id": "Mengendarai Sepeda Motor." },
  { "en": "Apa Itu Memori Eksplisit Manusia?", "id": "Ingatan Sadar Fakta." },
  { "en": "Mnemonik Lebih Berperan Di Mana?", "id": "Pada Memori Eksplisit." },
  { "en": "Bagaimana Mengajarkan Mnemonik Pada Anak?", "id": "Gunakan Lagu Dan Gambar." },
  { "en": "Pada Usia Berapa Anak Siap?", "id": "Sekitar Enam Tahun." },
  { "en": "Apa Itu Efek Gambar Superioritas?", "id": "Gambar Lebih Mudah Diingat." },
  { "en": "Mengapa Gambar Lebih Mudah Diingat?", "id": "Diproses Otak Berbeda." },
  { "en": "Apa Itu Lupa Termotivasi (Motivated Forgetting)?", "id": "Secara Sadar Melupakan." },
  { "en": "Apakah Teknik Relaksasi Dapat Membantu?", "id": "Ya, Mengurangi Hormon Stres." },
  { "en": "Bagaimana Mengingat Angka Biner Panjang?", "id": "Kelompokkan Jadi Tiga Digit." },
  { "en": "Apakah Ada Jadwal Peninjauan Ideal?", "id": "Sistem Leitner Populer." },
  { "en": "Apa Itu Sistem Leitner (Leitner System)?", "id": "Sistem Kotak Kartu Flash." },
  { "en": "Bagaimana Cara Kerja Sistem Leitner?", "id": "Kartu Sulit Lebih Sering." },
  { "en": "Apa Peran Asam Lemak Omega-3?", "id": "Membangun Membran Sel Otak." },
  { "en": "Sumber Makanan Omega-3 Terbaik?", "id": "Ikan Salmon, Sarden." },
  { "en": "Bagaimana Jika Mnemonik Menjadi Rumit?", "id": "Sederhanakan Asosiasi Anda." },
  { "en": "Apa Itu Efek Plasebo Dalam Belajar?", "id": "Keyakinan Meningkatkan Hasil." },
  { "en": "Bagaimana Membangun Keyakinan Pada Memori?", "id": "Rayakan Kemenangan Kecil." },
  { "en": "Apa Itu 'Memory Athlete' Profesional?", "id": "Atlet Kompetisi Memori." },
  { "en": "Berapa Lama Mereka Berlatih Sehari?", "id": "Beberapa Jam Sehari." },
  { "en": "Bagaimana Cara Mengingat Siklus Biologi?", "id": "Gambarkan Sebagai Diagram Lingkaran." },
  { "en": "Apakah Emosi Negatif Mempengaruhi Ingatan?", "id": "Bisa Menguatkan Atau Mengaburkan." },
  { "en": "Bagaimana Mengingat Hierarki Atau Struktur?", "id": "Gunakan Sistem Pohon." },
  { "en": "Apa Itu 'Flashbulb Memory'?", "id": "Ingatan Jelas Peristiwa Mengejutkan." },
  { "en": "Apakah 'Flashbulb Memory' Selalu Akurat?", "id": "Tidak, Bisa Berubah." },
  { "en": "Bagaimana Mengingat Notasi Catur?", "id": "Asosiasikan Dengan Gambar." },
  { "en": "Apakah Kepribadian Mempengaruhi Gaya Belajar?", "id": "Ya, Cenderung Begitu." },
  { "en": "Gaya Belajar Apa Yang Paling Umum?", "id": "Visual, Auditori, Kinestetik." },
  { "en": "Mnemonik Mana Untuk Pembelajar Kinestetik?", "id": "Mnemonik Berbasis Tindakan." },
  { "en": "Apa Itu Efek Posisi Serial?", "id": "Gabungan Primacy Recency." },
  { "en": "Bagaimana Mengatasi Informasi Bagian Tengah?", "id": "Beri Perhatian Ekstra." },
  { "en": "Apakah Puasa Intermiten Baik Untuk Otak?", "id": "Beberapa Studi Menunjukkan Manfaat." },
  { "en": "Bagaimana Puasa Dapat Membantu Otak?", "id": "Memicu Perbaikan Seluler." },
  { "en": "Apa Beda Loci Dan 'Peg System'?", "id": "Loci Gunakan Lokasi." },
  { "en": "Teknik Mana Lebih Fleksibel Digunakan?", "id": "Sistem Pasak (Peg System)." },
  { "en": "Bagaimana Mengingat Informasi Dengan Cepat?", "id": "Gunakan Teknik Paling Familiar." },
  { "en": "Apakah Tawa Bisa Meningkatkan Memori?", "id": "Ya, Melepaskan Endorfin." },
  { "en": "Apa Itu 'Keyword Method' Untuk Bahasa?", "id": "Cari Kata Mirip." },
  { "en": "Berikan Contoh 'Keyword Method'?", "id": "Chat (Kucing) Dengan Kaca." },
  { "en": "Bagaimana Mengingat Arah Mata Angin?", "id": "Gunakan Akrostik Sederhana." },
  { "en": "Apa Beda Istana Dan Perjalanan Memori?", "id": "Perjalanan Adalah Rute." },
  { "en": "Mana Yang Lebih Baik Untuk Pemula?", "id": "Perjalanan (Journey) Lebih Mudah." },
  { "en": "Bagaimana Menghindari Informasi Menjadi Tercampur?", "id": "Gunakan Istana Berbeda." },
  { "en": "Apa Itu Efek Spasi Antar Materi?", "id": "Sama Seperti Interleaving." },
  { "en": "Bagaimana Cara 'Memanaskan' Otak?", "id": "Dengan Latihan Sederhana." },
  { "en": "Contoh Latihan Pemanasan Otak?", "id": "Menghitung Mundur Cepat." },
  { "en": "Apakah Multitasking Sebenarnya Efektif?", "id": "Tidak, Mengurangi Efisiensi." },
  { "en": "Apa Itu 'Chunking' Dalam Praktik?", "id": "Membaca Tiga Kata Sekaligus." },
  { "en": "Bagaimana Mengingat Geografi Sebuah Peta?", "id": "Ubah Negara Jadi Gambar." },
  { "en": "Apa Hubungan Postur Tubuh Dan Ingatan?", "id": "Postur Tegak Meningkatkan Fokus." },
  { "en": "Apakah Ada Sisi Negatif Mnemonik?", "id": "Bisa Memakan Waktu." },
  { "en": "Bagaimana Mengatasi Sisi Negatifnya?", "id": "Latihan Membuatnya Cepat." },
  { "en": "Apa Investasi Terbaik Untuk Ingatan?", "id": "Waktu Dan Konsistensi." },
  { "en": "Apa Tujuan Akhir Belajar Mnemonik?", "id": "Belajar Lebih Efektif." },
  { "en": "Apa Itu Sistem Dominic O'Brien?", "id": "Sistem Angka-Huruf Spesifik." },
  { "en": "Apa Beda Sistem Dominic Dan Mayor?", "id": "Penetapan Huruf Berbeda." },
  { "en": "Sistem Dominic Mengubah Angka Menjadi Apa?", "id": "Inisial Nama Orang." },
  { "en": "Apa Itu Sistem Pasak Tubuh?", "id": "Menggunakan Bagian Tubuh." },
  { "en": "Sebutkan Contoh Pasak Tubuh?", "id": "Kepala, Mata, Hidung." },
  { "en": "Apa Itu Interferensi Proaktif?", "id": "Ingatan Lama Mengganggu Baru." },
  { "en": "Apa Itu Interferensi Retroaktif?", "id": "Ingatan Baru Mengganggu Lama." },
  { "en": "Bagaimana Mnemonik Mengurangi Interferensi?", "id": "Membuat Jejak Unik." },
  { "en": "Posisi Mnemonik Di Taksonomi Bloom?", "id": "Tingkat Mengingat (Remembering)." },
  { "en": "Apakah Mnemonik Membantu Tingkat Analisis?", "id": "Secara Tidak Langsung." },
  { "en": "Apa Itu Sinestesia Buatan?", "id": "Menggabungkan Indra Sengaja." },
  { "en": "Bagaimana Menggunakan Sinestesia Buatan?", "id": "Beri Warna Pada Angka." },
  { "en": "Emosi Apa Lebih Kuat Diingat?", "id": "Emosi Negatif Kuat." },
  { "en": "Haruskah Menggunakan Gambaran Mengerikan?", "id": "Gunakan Dengan Bijak." },
  { "en": "Apa Itu Efek 'Earworm'?", "id": "Lagu Terngiang-ngiang Terus." },
  { "en": "Bagaimana Memanfaatkan Efek 'Earworm'?", "id": "Buat Jingle Informasi." },
  { "en": "Bagaimana Mengarsipkan Istana Memori?", "id": "Berhenti Mengunjunginya Lagi." },
  { "en": "Berapa Lama Sampai Gambar Luntur?", "id": "Tergantung Kekuatan Asosiasi." },
  { "en": "Apa Guna Jurnal Mnemonik Harian?", "id": "Melacak Kemajuan Latihan." },
  { "en": "Bisakah Loci Untuk Argumen Filosofis?", "id": "Ya, Simbolkan Setiap Poin." },
  { "en": "Apa Itu 'Memory Consolidation'?", "id": "Proses Penguatan Memori." },
  { "en": "Aktivitas Apa Yang Mengganggu Konsolidasi?", "id": "Kurang Tidur Berkualitas." },
  { "en": "Apa Itu 'Source Amnesia'?", "id": "Lupa Sumber Informasi." },
  { "en": "Bagaimana Mnemonik Bisa Menyebabkan Itu?", "id": "Terlalu Fokus Pada Teknik." },
  { "en": "Bagaimana Mengingat Klasifikasi Ilmiah?", "id": "Gunakan Akrostik Jenaka." },
  { "en": "Contoh Akrostik Klasifikasi Ilmiah?", "id": "King Philip Came Over." },
  { "en": "Apakah Kafein Benar-Benar Membantu?", "id": "Meningkatkan Kewaspadaan Sesaat." },
  { "en": "Apa Efek Jangka Panjang Kafein?", "id": "Bisa Mengganggu Kualitas Tidur." },
  { "en": "Apa Itu Teknik 'Shadowing'?", "id": "Mengulang Apa Yang Didengar." },
  { "en": "Teknik 'Shadowing' Melatih Memori Apa?", "id": "Memori Auditori Jangka Pendek." },
  { "en": "Apa Itu Efek Zeigarnik Dalam Psikologi?", "id": "Mengingat Tugas Belum Selesai." },
  { "en": "Bagaimana Memanfaatkan Efek Zeigarnik?", "id": "Jangan Selesaikan Satu Bab." },
  { "en": "Apakah Meditasi Mindfulness Membantu?", "id": "Ya, Melatih Fokus Perhatian." },
  { "en": "Apa Beda Fokus Dan Konsentrasi?", "id": "Fokus Adalah Satu Titik." },
  { "en": "Bisakah Menggunakan Mnemonik Untuk Seni?", "id": "Ya, Mengingat Gaya Seniman." },
  { "en": "Bagaimana Mengingat Gaya Lukisan?", "id": "Fokus Pada Ciri Khas." },
  { "en": "Apa Itu 'Memory Reconsolidation'?", "id": "Proses Pembaruan Memori." },
  { "en": "Kapan 'Memory Reconsolidation' Terjadi?", "id": "Saat Mengingat Sesuatu." },
  { "en": "Bagaimana Cara Mengingat Struktur Kimia?", "id": "Ubah Menjadi Bentuk Familiar." },
  { "en": "Apa Itu Hipokampus Di Dalam Otak?", "id": "Pusat Pembelajaran Dan Memori." },
  { "en": "Bagaimana Latihan Mnemonik Merangsang Hipokampus?", "id": "Menciptakan Jalur Saraf Baru." },
  { "en": "Apakah Cokelat Hitam Baik Untuk Otak?", "id": "Ya, Mengandung Flavonoid." },
  { "en": "Apa Manfaat Dari Flavonoid?", "id": "Meningkatkan Aliran Darah." },
  { "en": "Bagaimana Mengingat Garis Waktu Sejarah?", "id": "Ubah Tanggal Menjadi Gambar." },
  { "en": "Apa Itu Memori Otobiografi Seseorang?", "id": "Ingatan Kisah Hidup." },
  { "en": "Bagaimana Mnemonik Dapat Membantu Lansia?", "id": "Mengingat Jadwal Minum Obat." },
  { "en": "Apa Itu 'Cognitive Reserve'?", "id": "Kemampuan Otak Melawan Kerusakan." },
  { "en": "Apakah Belajar Mnemonik Membangun 'Reserve'?", "id": "Ya, Sangat Membantu." },
  { "en": "Bagaimana Cara Mengingat Hukum Fisika?", "id": "Buat Akronim Dari Rumus." },
  { "en": "Bisakah Mnemonik Digunakan Untuk Terapi?", "id": "Dalam Beberapa Kasus." },
  { "en": "Terapi Apa Yang Menggunakan Asosiasi?", "id": "Terapi Perilaku Kognitif." },
  { "en": "Apa Itu 'Google Effect'?", "id": "Cenderung Lupa Informasi." },
  { "en": "Mengapa 'Google Effect' Bisa Terjadi?", "id": "Karena Mudah Dicari." },
  { "en": "Bagaimana Mnemonik Melawan 'Google Effect'?", "id": "Dengan Internalisasi Informasi." },
  { "en": "Apakah Kondisi Emosional Mempengaruhi Belajar?", "id": "Sangat, Sangat Mempengaruhi." },
  { "en": "Suasana Hati Apa Terbaik Untuk Belajar?", "id": "Tenang Dan Positif." },
  { "en": "Bagaimana Jika Merasa Terlalu Lelah?", "id": "Istirahat, Jangan Memaksa." },
  { "en": "Apa Itu Sistem Pasak Alfabet?", "id": "Setiap Huruf Punya Gambar." },
  { "en": "Contoh Pasak Alfabet Untuk A?", "id": "Apel Atau Astronot." },
  { "en": "Bagaimana Mengingat Daftar Tugas Harian?", "id": "Gunakan Sistem Pasak." },
  { "en": "Apakah Menulis Tangan Lebih Baik?", "id": "Ya, Melibatkan Lebih Banyak Otak." },
  { "en": "Mengapa Menulis Tangan Lebih Unggul?", "id": "Gerakan Fisik Membantu." },
  { "en": "Bagaimana Mengingat Kesalahan Umum Diri?", "id": "Buat Akronim Kesalahan." },
  { "en": "Apakah Menceritakan Kembali Materi Membantu?", "id": "Ya, Sangat Membantu." },
  { "en": "Kepada Siapa Sebaiknya Menceritakan Kembali?", "id": "Bisa Ke Diri Sendiri." },
  { "en": "Apa Itu 'Chunking' Dalam Bahasa?", "id": "Mempelajari Frasa, Bukan Kata." },
  { "en": "Bagaimana Mengingat Aturan Tata Bahasa?", "id": "Buat Lagu Atau Rima." },
  { "en": "Apa Itu 'Procedural Memory'?", "id": "Ingatan Cara Melakukan Sesuatu." },
  { "en": "Apakah Mnemonik Membantu Memori Prosedural?", "id": "Untuk Langkah-Langkah Awal." },
  { "en": "Bagaimana Mengingat Langkah-Langkah Resep?", "id": "Visualisasikan Setiap Langkah." },
  { "en": "Apakah Interaksi Sosial Meningkatkan Memori?", "id": "Ya, Merangsang Fungsi Otak." },
  { "en": "Bagaimana Menggabungkan Loci Dengan Sistem Mayor?", "id": "Letakkan Gambar Angka Di Lokasi." },
  { "en": "Apakah Ada Batasan Umur Untuk Belajar?", "id": "Tidak, Otak Selalu Plastis." },
  { "en": "Apa Itu 'Brain Atrophy'?", "id": "Penyusutan Volume Otak." },
  { "en": "Bisakah Latihan Mental Mencegahnya?", "id": "Bisa Membantu Memperlambat." },
  { "en": "Bagaimana Mengingat Anatomi Otot Manusia?", "id": "Kelompokkan Berdasarkan Lokasi." },
  { "en": "Apakah Mungkin Kelebihan Informasi?", "id": "Ya, Menyebabkan Kelelahan Mental." },
  { "en": "Bagaimana Cara Mengatasinya?", "id": "Ambil Jeda Istirahat." },
  { "en": "Apa Itu 'Encoding Specificity Principle'?", "id": "Konteks Pengkodean Penting." },
  { "en": "Bagaimana Prinsip Ini Bekerja?", "id": "Isyarat Saat Belajar Membantu." },
  { "en": "Apakah Belajar Di Luar Ruangan Baik?", "id": "Bisa Memberi Stimulasi." },
  { "en": "Risiko Apa Belajar Di Luar Ruangan?", "id": "Banyak Potensi Gangguan." },
  { "en": "Bagaimana Mengingat Simbol Peta Geografi?", "id": "Asosiasikan Simbol Dengan Artinya." },
  { "en": "Apa Itu 'Baker-Baker Paradox'?", "id": "Nama Sulit Diingat." },
  { "en": "Mengapa Nama Orang Sulit Diingat?", "id": "Kurang Memiliki Konteks." },
  { "en": "Bagaimana Mengatasi Paradoks 'Baker-Baker'?", "id": "Beri Konteks Pada Nama." },
  { "en": "Apakah Minum Air Putih Cukup?", "id": "Sangat Penting Untuk Otak." },
  { "en": "Apa Tanda Otak Butuh Istirahat?", "id": "Membaca Ulang Kalimat." },
  { "en": "Berapa Lama Istirahat Singkat Ideal?", "id": "Lima Sampai Sepuluh Menit." },
  { "en": "Apa Itu 'Déjà Vu'?", "id": "Merasa Pernah Mengalami." },
  { "en": "Apakah 'Déjà Vu' Berhubungan Dengan Memori?", "id": "Kesalahan Proses Memori." },
  { "en": "Bagaimana Mengingat Fakta Tentang Planet?", "id": "Buat Akrostik Urutan." },
  { "en": "Apa Teknik Terbaik Untuk Auditori?", "id": "Rekam Dan Dengarkan." },
  { "en": "Apakah Kepercayaan Diri Mempengaruhi Ingatan?", "id": "Ya, Efek Plasebo." },
  { "en": "Bagaimana Membangun Kepercayaan Pada Memori?", "id": "Mulai Dari Tugas Kecil." },
  { "en": "Apa Langkah Paling Sulit Dalam Mnemonik?", "id": "Memulai Dan Konsisten." },
  { "en": "Siapa Bapak Seni Ingatan (Art of Memory)?", "id": "Simonides Dari Ceos." },
  { "en": "Apa Peran Mnemonik Sebelum Mesin Cetak?", "id": "Menyimpan Pengetahuan Kolektif." },
  { "en": "Budaya Apa Terkenal Dengan Tradisi Lisan?", "id": "Budaya Yunani Kuno." },
  { "en": "Apa Itu 'Long-Term Potentiation' (LTP)?", "id": "Penguatan Sinaps Saraf." },
  { "en": "Bagaimana Mnemonik Memicu Proses LTP?", "id": "Dengan Stimulasi Berulang." },
  { "en": "Apa Itu 'Kesulitan Yang Diinginkan'?", "id": "Hambatan Yang Membantu." },
  { "en": "Berikan Contoh 'Kesulitan Yang Diinginkan'?", "id": "Menguji Diri Sendiri." },
  { "en": "Apa Peran Korteks Prefrontal Dalam Memori?", "id": "Memori Kerja, Pengambilan." },
  { "en": "Bisakah Bau Menjadi Pasak Memori?", "id": "Ya, Sangat Kuat." },
  { "en": "Bisakah Rasa Menjadi Pasak Memori?", "id": "Ya, Tapi Kurang Praktis." },
  { "en": "Apa Itu Efek Kejelasan (Vividness Effect)?", "id": "Informasi Jelas Menonjol." },
  { "en": "Bagaimana Menciptakan Efek Kejelasan?", "id": "Gunakan Gambaran Ekstrem." },
  { "en": "Apa Risiko Ketergantungan Pada Mnemonik?", "id": "Kurang Memahami Konsep." },
  { "en": "Bagaimana Mengingat Data Yang Sering Berubah?", "id": "Update Istana Memori." },
  { "en": "Apa Itu Memori Deklaratif Manusia?", "id": "Ingatan Fakta, Peristiwa." },
  { "en": "Apa Itu Memori Non-Deklaratif?", "id": "Ingatan Keterampilan, Kebiasaan." },
  { "en": "Apakah Lupa Adalah Proses Pasif?", "id": "Tidak, Itu Proses Aktif." },
  { "en": "Bagaimana Otak Secara Aktif Melupakan?", "id": "Melemahkan Koneksi Saraf." },
  { "en": "Apa Itu 'The Method of Ad Herennium'?", "id": "Teks Latin Kuno." },
  { "en": "Apa Isi Teks Latin Tersebut?", "id": "Aturan Seni Berbicara." },
  { "en": "Apa Itu Efek Humor Dalam Mengingat?", "id": "Hal Lucu Lebih Diingat." },
  { "en": "Bagaimana Mengingat Informasi Yang Kering?", "id": "Tambahkan Elemen Humor." },
  { "en": "Apa Perbedaan Antara Latihan Dan Praktik?", "id": "Praktik Punya Tujuan." },
  { "en": "Bagaimana Cara Berlatih Secara Efektif?", "id": "Dengan Umpan Balik." },
  { "en": "Apa Itu 'Cognitive Load' Dalam Belajar?", "id": "Beban Mental Total." },
  { "en": "Bagaimana Mnemonik Mengurangi 'Cognitive Load'?", "id": "Dengan Mengelompokkan Informasi." },
  { "en": "Apa Peran Amigdala Dalam Memori?", "id": "Memproses Ingatan Emosional." },
  { "en": "Bagaimana Cara Mengaktifkan Amigdala Positif?", "id": "Gunakan Gambaran Menyenangkan." },
  { "en": "Bisakah Mnemonik Untuk Mengingat Musik?", "id": "Ya, Notasi Dan Ritme." },
  { "en": "Apa Itu 'Memory Scaffolding'?", "id": "Membangun Di Atas Pengetahuan." },
  { "en": "Bagaimana Cara Menerapkan 'Scaffolding'?", "id": "Hubungkan Baru Dengan Lama." },
  { "en": "Apa Hubungan Antara Kreativitas Dan Memori?", "id": "Saling Memperkuat Satu Sama Lain." },
  { "en": "Bisakah Mnemonik Meningkatkan Kemampuan Kreativitas?", "id": "Ya, Melatih Asosiasi." },
  { "en": "Apa Itu 'Cryptomnesia' Dalam Memori?", "id": "Lupa Bahwa Itu Ingatan." },
  { "en": "Bagaimana Cara Menghindari 'Cryptomnesia'?", "id": "Selalu Catat Sumber." },
  { "en": "Bagaimana Mengingat Angka Konstanta Matematika?", "id": "Buat Kalimat Dari Angka." },
  { "en": "Apa Itu 'Reminiscence Bump'?", "id": "Mengingat Masa Remaja." },
  { "en": "Mengapa Masa Remaja Lebih Diingat?", "id": "Banyak Pengalaman Pertama." },
  { "en": "Apakah Meditasi Dapat Meningkatkan Memori Kerja?", "id": "Ya, Terbukti Secara Ilmiah." },
  { "en": "Berapa Lama Meditasi Yang Dianjurkan?", "id": "Sepuluh Menit Sehari." },
  { "en": "Bagaimana Mengingat Konsep Fisika Kuantum?", "id": "Gunakan Analogi Sederhana." },
  { "en": "Apa Itu 'Spaced Retrieval Practice'?", "id": "Mengambil Ingatan Berjarak." },
  { "en": "Apa Manfaat Dari Praktik Tersebut?", "id": "Memperkuat Jalur Pengambilan." },
  { "en": "Apa Itu 'Misinformation Effect'?", "id": "Informasi Salah Merusak Ingatan." },
  { "en": "Bagaimana Cara Melawan Efek Tersebut?", "id": "Verifikasi Sumber Informasi." },
  { "en": "Apakah Lingkungan Yang Kaya Stimulasi Baik?", "id": "Ya, Untuk Perkembangan Otak." },
  { "en": "Contoh Lingkungan Kaya Stimulasi?", "id": "Membaca, Belajar Musik." },
  { "en": "Bagaimana Mengingat Langkah-Langkah Pertolongan Pertama?", "id": "Gunakan Akronim Darurat." },
  { "en": "Apakah Ada Batasan Untuk Metode Loci?", "id": "Membutuhkan Persiapan Mental." },
  { "en": "Bagaimana Cara 'Memperbaiki' Mnemonik Rusak?", "id": "Ciptakan Asosiasi Baru." },
  { "en": "Apa Itu Efek Konsistensi (Consistency Bias)?", "id": "Mengingat Sesuai Keyakinan." },
  { "en": "Apakah Tidur Siang Membantu Ingatan?", "id": "Ya, Untuk Konsolidasi." },
  { "en": "Berapa Durasi Tidur Siang Ideal?", "id": "Dua Puluh Menit." },
  { "en": "Bagaimana Cara Mengingat Nama-Nama Bintang?", "id": "Buat Pola Sendiri." },
  { "en": "Apa Itu 'Semantic Network Model'?", "id": "Model Jaringan Makna." },
  { "en": "Bagaimana Mnemonik Bekerja Dalam Model Itu?", "id": "Menciptakan Simpul Baru." },
  { "en": "Apakah Latihan Fisik Kompleks Membantu?", "id": "Ya, Meningkatkan Koordinasi Otak." },
  { "en": "Contoh Latihan Fisik Kompleks?", "id": "Menari Atau Bela Diri." },
  { "en": "Apa Itu 'Transfer-Appropriate Processing'?", "id": "Kecocokan Proses Belajar." },
  { "en": "Bagaimana Menerapkan Prinsip Tersebut?", "id": "Latih Seperti Ujian." },
  { "en": "Apakah Menggambar Memori Dari Pikiran Membantu?", "id": "Ya, Memperkuat Detail." },
  { "en": "Apa Itu 'Levels of Processing Effect'?", "id": "Pemrosesan Dalam Lebih Baik." },
  { "en": "Bagaimana Cara Memproses Informasi Mendalam?", "id": "Hubungkan Dengan Makna." },
  { "en": "Apakah Curah Hujan Mempengaruhi Kemampuan Kognitif?", "id": "Secara Tidak Langsung." },
  { "en": "Bagaimana Mengingat Jaringan Transportasi Umum?", "id": "Beri Warna Pada Rute." },
  { "en": "Apa Itu Efek 'Next-in-Line'?", "id": "Lupa Apa Kata Orang." },
  { "en": "Mengapa Efek 'Next-in-Line' Terjadi?", "id": "Fokus Pada Diri Sendiri." },
  { "en": "Bagaimana Mengatasinya Dalam Percakapan?", "id": "Dengarkan Dengan Penuh." },
  { "en": "Bisakah Menggunakan Istana Memori Kolaboratif?", "id": "Bisa, Untuk Tim." },
  { "en": "Apa Tantangan Istana Memori Kolaboratif?", "id": "Persepsi Lokasi Berbeda." },
  { "en": "Apakah Permainan Asah Otak Efektif?", "id": "Efektif Untuk Permainannya." },
  { "en": "Bagaimana Agar Manfaatnya Lebih Umum?", "id": "Variasikan Jenis Latihan." },
  { "en": "Bagaimana Mengingat Istilah Medis Kompleks?", "id": "Pecah Menjadi Bagian." },
  { "en": "Apa Itu 'The Bizarreness Effect'?", "id": "Hal Aneh Mudah Diingat." },
  { "en": "Apakah Selalu Harus Aneh?", "id": "Tidak, Yang Penting Berkesan." },
  { "en": "Apakah Ada Makanan Yang Merusak Memori?", "id": "Makanan Olahan Tinggi." },
  { "en": "Bagaimana Polusi Udara Mempengaruhi Otak?", "id": "Menyebabkan Peradangan Otak." },
  { "en": "Bagaimana Cara 'Membersihkan' Istana Memori?", "id": "Imajinasikan Lokasi Kosong." },
  { "en": "Apa Itu 'Verbatim Memory'?", "id": "Mengingat Kata Demi Kata." },
  { "en": "Apakah Mnemonik Membantu Memori 'Verbatim'?", "id": "Ya, Dengan Akrostik." },
  { "en": "Apa Itu 'Gist Memory'?", "id": "Mengingat Inti Informasinya." },
  { "en": "Mana Yang Lebih Penting Sehari-Hari?", "id": "Memori Inti (Gist)." },
  { "en": "Bagaimana Mengingat Sandi Wifi Panjang?", "id": "Ubah Huruf Jadi Cerita." },
  { "en": "Apakah Musik Latar Bervokal Mengganggu?", "id": "Ya, Dapat Mengganggu." },
  { "en": "Jenis Suara Apa Yang Membantu Fokus?", "id": "Suara Alam, White Noise." },
  { "en": "Apa Itu 'Mood-Congruent Memory'?", "id": "Ingatan Sesuai Suasana Hati." },
  { "en": "Bagaimana Menggunakan Efek Tersebut Secara Positif?", "id": "Ciptakan Suasana Belajar Baik." },
  { "en": "Apa Beda Sistem PAO Dan Dominic?", "id": "PAO Lebih Deskriptif." },
  { "en": "Mana Yang Lebih Cepat Untuk Dipelajari?", "id": "Sistem Dominic O'Brien." },
  { "en": "Bagaimana Mengingat Jadwal Kelas Kuliah?", "id": "Gunakan Loci Atau Warna." },
  { "en": "Apa Itu 'Prospective Memory'?", "id": "Mengingat Niat Masa Depan." },
  { "en": "Bagaimana Melatih 'Prospective Memory'?", "id": "Gunakan Pemicu Visual." },
  { "en": "Apakah Mengajarkan Kembali Itu Efektif?", "id": "Sangat Efektif Sekali." },
  { "en": "Apa Prinsip Psikologis Di Baliknya?", "id": "Efek Generasi, Protege." },
  { "en": "Apa Langkah Terpenting Setelah Latihan?", "id": "Istirahat Dan Refleksi." },
  { "en": "Apa Itu 'Lexicon' Mnemonik Pribadi?", "id": "Kamus Gambar Mental." },
  { "en": "Mengapa Perlu Membangun 'Lexicon' Pribadi?", "id": "Mempercepat Proses Asosiasi." },
  { "en": "Bisakah VR (Virtual Reality) Membantu Loci?", "id": "Ya, Sangat Imersif." },
  { "en": "Apa Keuntungan Menggunakan VR Untuk Loci?", "id": "Menciptakan Ruang Tak Terbatas." },
  { "en": "Kapan Sebaiknya Memilih Sistem Dominic?", "id": "Untuk Angka Dan Kartu." },
  { "en": "Kapan Sebaiknya Memilih Sistem Mayor?", "id": "Untuk Kosakata Dan Konsep." },
  { "en": "Bagaimana Menggabungkan Sistem Pasak Dan Loci?", "id": "Gantung Pasak Di Lokasi." },
  { "en": "Aplikasi Anki Lebih Baik Dari Loci?", "id": "Keduanya Punya Kelebihan." },
  { "en": "Apa Keunggulan Utama Aplikasi Anki?", "id": "Pengulangan Berjarak Otomatis." },
  { "en": "Apa Itu 'Willful Forgetting'?", "id": "Melupakan Sesuatu Sengaja." },
  { "en": "Bagaimana Cara Melakukan 'Willful Forgetting'?", "id": "Ganti Dengan Memori Baru." },
  { "en": "Bagaimana Mengingat Lukisan Abstrak?", "id": "Fokus Pada Bentuk, Warna." },
  { "en": "Apa Peran Sel Glial Dalam Memori?", "id": "Mendukung Fungsi Neuron." },
  { "en": "Apa Itu 'Jamais Vu'?", "id": "Merasa Asing Dengan Familiar." },
  { "en": "Apa Peran Otak Kecil (Cerebellum)?", "id": "Memori Prosedural, Keterampilan." },
  { "en": "Apakah Gerakan Mata Mempengaruhi Ingatan?", "id": "Gerakan Horizontal Membantu." },
  { "en": "Apa Itu 'The Proust Effect'?", "id": "Ingatan Dipicu Oleh Rasa." },
  { "en": "Bagaimana Cara Mengingat Struktur Lagu?", "id": "Gunakan Kode Warna." },
  { "en": "Apa Itu 'Memory Editing'?", "id": "Mengubah Detail Sebuah Ingatan." },
  { "en": "Apakah 'Memory Editing' Mungkin Dilakukan?", "id": "Ya, Saat Rekonsolidasi." },
  { "en": "Apa Itu Efek Telescoping (Telescoping Effect)?", "id": "Kesalahan Persepsi Waktu." },
  { "en": "Bagaimana Mengingat Silsilah Keluarga Besar?", "id": "Gunakan Diagram Pohon." },
  { "en": "Apakah Personalitas Mempengaruhi Tipe Memori?", "id": "Ya, Secara Tidak Langsung." },
  { "en": "Apa Itu 'Sensory Memory'?", "id": "Ingatan Indra Sangat Singkat." },
  { "en": "Berapa Lama 'Sensory Memory' Bertahan?", "id": "Kurang Dari Satu Detik." },
  { "en": "Bagaimana Cara Mengingat Gerakan Tarian?", "id": "Fokus Pada Aliran Gerak." },
  { "en": "Apa Itu 'Implicit Learning'?", "id": "Belajar Tanpa Sadar." },
  { "en": "Contoh 'Implicit Learning' Sehari-Hari?", "id": "Mempelajari Rute Baru." },
  { "en": "Bagaimana Hormon Oksitosin Mempengaruhi Memori?", "id": "Memperkuat Ikatan Sosial." },
  { "en": "Apa Itu Teknik 'Staging' Di Loci?", "id": "Mengubah Tema Satu Lokasi." },
  { "en": "Apa Manfaat Dari Teknik 'Staging'?", "id": "Menghemat Ruang Mental." },
  { "en": "Bagaimana Mengingat Data Statistik Kompleks?", "id": "Ubah Angka Jadi Grafik." },
  { "en": "Apa Itu 'Hindsight Bias'?", "id": "Merasa Sudah Tahu Jawabannya." },
  { "en": "Bagaimana 'Hindsight Bias' Menghambat Belajar?", "id": "Mengurangi Usaha Mengingat." },
  { "en": "Apakah Bahasa Yang Digunakan Mempengaruhi Memori?", "id": "Ya, Sangat Berpengaruh." },
  { "en": "Apa Itu Hipotesis Sapir-Whorf?", "id": "Bahasa Membentuk Pikiran." },
  { "en": "Bagaimana Mengingat Argumen Dalam Debat?", "id": "Gunakan Metode Loci." },
  { "en": "Apa Peran Kortisol Berlebih?", "id": "Dapat Merusak Sel Otak." },
  { "en": "Teknik Apa Untuk Mengurangi Kortisol?", "id": "Pernapasan Dalam, Meditasi." },
  { "en": "Apa Itu 'Choice-Supportive Bias'?", "id": "Mengingat Pilihan Kita Baik." },
  { "en": "Bagaimana Mengingat Formasi Tim Olahraga?", "id": "Visualisasikan Di Lapangan." },
  { "en": "Apa Beda Memori Dan Pengetahuan?", "id": "Pengetahuan Adalah Informasi Terstruktur." },
  { "en": "Apakah Hewan Memiliki Memori Episodik?", "id": "Beberapa Hewan Menunjukkannya." },
  { "en": "Bagaimana Mengingat Siklus Hidup Produk?", "id": "Gunakan Analogi Kelahiran." },
  { "en": "Apa Itu 'The Picture Superiority Effect'?", "id": "Gambar Lebih Unggul." },
  { "en": "Bagaimana Menggunakan Efek Ini Maksimal?", "id": "Selalu Gunakan Gambar." },
  { "en": "Apa Itu 'The Spacing Effect'?", "id": "Belajar Berjeda Lebih Baik." },
  { "en": "Mengapa Belajar Maraton Tidak Efektif?", "id": "Menyebabkan Kelelahan Kognitif." },
  { "en": "Bagaimana Mengingat Alur Cerita Film?", "id": "Fokus Pada Titik Plot." },
  { "en": "Apa Itu 'Childhood Amnesia'?", "id": "Lupa Masa Kecil Awal." },
  { "en": "Mengapa Kita Mengalami 'Childhood Amnesia'?", "id": "Perkembangan Otak, Bahasa." },
  { "en": "Apakah Ada Batas Kecepatan Mengingat?", "id": "Ya, Dibatasi Kecepatan Neuron." },
  { "en": "Bagaimana Cara Mempercepat Proses Mengingat?", "id": "Dengan Latihan Intensif." },
  { "en": "Apa Itu 'Engram' Dalam Neurosains?", "id": "Jejak Fisik Memori." },
  { "en": "Apakah 'Engram' Sudah Ditemukan?", "id": "Masih Dalam Penelitian." },
  { "en": "Bagaimana Mengingat Konsep Ekonomi Abstrak?", "id": "Gunakan Contoh Nyata." },
  { "en": "Apa Itu 'Availability Heuristic'?", "id": "Mengandalkan Contoh Paling Mudah." },
  { "en": "Bagaimana 'Heuristic' Ini Mempengaruhi Memori?", "id": "Bisa Menimbulkan Bias." },
  { "en": "Apakah Tulisan Tangan Mempengaruhi Memori?", "id": "Ya, Lebih Baik Dari Mengetik." },
  { "en": "Mengapa Menulis Tangan Lebih Baik?", "id": "Melibatkan Proses Motorik." },
  { "en": "Bagaimana Mengingat Posisi Bidak Catur?", "id": "Gunakan Teknik Chunking." },
  { "en": "Apa Itu 'The Pegword Method'?", "id": "Sama Seperti Sistem Pasak." },
  { "en": "Bagaimana Mengingat Siklus Air?", "id": "Buat Cerita Interaktif." },
  { "en": "Apa Itu 'Self-Explanation' Dalam Belajar?", "id": "Menjelaskan Pada Diri Sendiri." },
  { "en": "Mengapa 'Self-Explanation' Sangat Efektif?", "id": "Menciptakan Koneksi Logis." },
  { "en": "Apa Itu 'The Testing Effect'?", "id": "Menguji Diri Memperkuat Ingatan." },
  { "en": "Bagaimana Cara Menguji Diri Efektif?", "id": "Tanpa Melihat Catatan." },
  { "en": "Apa Itu 'Verbatim Effect'?", "id": "Cenderung Lupa Kalimat Persis." },
  { "en": "Bagaimana Mengingat Kutipan Secara Persis?", "id": "Ulangi Dengan Ritme." },
  { "en": "Apa Itu 'The Wagner Effect'?", "id": "Tidur Memicu Wawasan." },
  { "en": "Bagaimana Memanfaatkan 'The Wagner Effect'?", "id": "Pikirkan Masalah Sebelum Tidur." },
  { "en": "Apakah Genetik Mempengaruhi Kemampuan Memori?", "id": "Ya, Ada Komponen Genetik." },
  { "en": "Bisakah Latihan Mengalahkan Faktor Genetik?", "id": "Ya, Sangat Mungkin." },
  { "en": "Bagaimana Mengingat Bahasa Isyarat?", "id": "Fokus Pada Bentuk Tangan." },
  { "en": "Apa Itu 'The Method of Loci'?", "id": "Sama Dengan Istana Memori." },
  { "en": "Apakah Warna Ruangan Mempengaruhi Belajar?", "id": "Warna Sejuk Menenangkan." },
  { "en": "Warna Apa Merangsang Kreativitas?", "id": "Hijau Dan Biru." },
  { "en": "Bagaimana Mengingat Nama Latin Tumbuhan?", "id": "Pecah Nama, Cari Arti." },
  { "en": "Apa Itu 'The Lag Effect'?", "id": "Jeda Lebih Lama Baik." },
  { "en": "Berapa Jeda Waktu Yang Optimal?", "id": "Tergantung Kompleksitas Materi." },
  { "en": "Apa Itu 'The Word Length Effect'?", "id": "Kata Pendek Lebih Mudah." },
  { "en": "Bagaimana Mengatasi Efek Tersebut?", "id": "Gunakan Akronim Atau Chunking." },
  { "en": "Apakah Aroma Kopi Membantu Belajar?", "id": "Meningkatkan Kewaspadaan Mental." },
  { "en": "Apa Risiko Terlalu Banyak Kafein?", "id": "Gelisah Dan Sulit Tidur." },
  { "en": "Bagaimana Mengingat Nomor Penerbangan Pesawat?", "id": "Gunakan Sistem Mayor." },
  { "en": "Apa Itu 'The Salience Effect'?", "id": "Item Menonjol Lebih Diingat." },
  { "en": "Bagaimana Membuat Informasi Lebih Menonjol?", "id": "Gunakan Warna Atau Ukuran." },
  { "en": "Apakah Meditasi Berjalan Membantu Ingatan?", "id": "Ya, Menggabungkan Gerakan." },
  { "en": "Bagaimana Mengingat Simbol-Simbol Listrik?", "id": "Asosiasikan Dengan Benda Nyata." },
  { "en": "Apa Itu 'The Part-Set Cuing Effect'?", "id": "Petunjuk Sebagian Menghambat." },
  { "en": "Mengapa Petunjuk Sebagian Bisa Menghambat?", "id": "Mengganggu Strategi Pengambilan." },
  { "en": "Bagaimana Mengingat Struktur Tulang Manusia?", "id": "Gunakan Akronim Dan Loci." },
  { "en": "Apa Hubungan Gut-Brain Axis?", "id": "Kesehatan Usus Mempengaruhi Otak." },
  { "en": "Makanan Apa Baik Untuk Kesehatan Usus?", "id": "Makanan Fermentasi, Probiotik." },
  { "en": "Apa Tujuan Utama Dari Latihan Memori?", "id": "Membuat Belajar Menyenangkan." },
  { "en": "Kapan Sebaiknya Tidak Menggunakan Mnemonik?", "id": "Saat Butuh Pemahaman." },
  { "en": "Bagaimana Memilih Informasi Untuk Diingat?", "id": "Pilih Konsep Kunci." },
  { "en": "Bagaimana Menyegarkan Gambar Loci Yang Pudar?", "id": "Kunjungi Ulang Dengan Detail." },
  { "en": "Apa Itu Memori Kolektif Suatu Bangsa?", "id": "Ingatan Yang Dibagi Kelompok." },
  { "en": "Apakah Monumen Itu Bentuk Mnemonik?", "id": "Ya, Mnemonik Budaya." },
  { "en": "Apa Itu 'Digital Dementia'?", "id": "Penurunan Kognitif Akibat Teknologi." },
  { "en": "Apa Itu Antarmuka Otak-Komputer (BCI)?", "id": "Penghubung Otak Dan Mesin." },
  { "en": "Bisakah AI (Artificial Intelligence) Membuat Mnemonik?", "id": "Ya, Sangat Mungkin." },
  { "en": "Bagaimana Mengatasi Plateau Latihan Memori?", "id": "Ubah Metode Latihan." },
  { "en": "Bagaimana Mengingat Rasa Anggur (Wine)?", "id": "Asosiasikan Dengan Gambar." },
  { "en": "Apa Itu 'The Generation Effect'?", "id": "Membuat Sendiri Lebih Baik." },
  { "en": "Bagaimana Menerapkan 'The Generation Effect'?", "id": "Buat Mnemonik Sendiri." },
  { "en": "Apa Itu 'The Von Restorff Effect'?", "id": "Item Unik Lebih Diingat." },
  { "en": "Bagaimana Menggunakan Efek Tersebut?", "id": "Buat Satu Item Aneh." },
  { "en": "Apa Beda Memori Jangka Pendek Dan Kerja?", "id": "Memori Kerja Aktif." },
  { "en": "Kapasitas Memori Kerja Berapa Item?", "id": "Sekitar Tujuh Item." },
  { "en": "Bagaimana Mengingat Kode Genetik DNA?", "id": "Gunakan Akronim Basa." },
  { "en": "Apa Itu 'Suggestibility' Dalam Memori?", "id": "Ingatan Terpengaruh Saran." },
  { "en": "Bagaimana Cara Menghindarinya Saat Belajar?", "id": "Fokus Pada Fakta." },
  { "en": "Apa Hubungan Antara Intuisi Dan Memori?", "id": "Intuisi Dari Pengalaman." },
  { "en": "Apakah Mungkin Mengingat Kelahiran Sendiri?", "id": "Sangat Tidak Mungkin." },
  { "en": "Apa Itu 'False Memory'?", "id": "Ingatan Palsu Tercipta." },
  { "en": "Bagaimana 'False Memory' Bisa Terbentuk?", "id": "Melalui Sugesti, Imajinasi." },
  { "en": "Apa Itu 'The Reminiscence Bump'?", "id": "Mengingat Kuat Masa Muda." },
  { "en": "Mengapa 'Reminiscence Bump' Bisa Terjadi?", "id": "Banyak Peristiwa Penting." },
  { "en": "Bagaimana Mengingat Rumus Kimia Organik?", "id": "Visualisasikan Struktur Molekul." },
  { "en": "Apa Itu 'The Tip-of-the-Tongue Phenomenon'?", "id": "Tahu Tapi Sulit Diucapkan." },
  { "en": "Bagaimana Cara Mengatasinya?", "id": "Rileks, Pikirkan Petunjuk." },
  { "en": "Apa Itu 'The Pollyanna Principle'?", "id": "Cenderung Mengingat Hal Positif." },
  { "en": "Bagaimana Prinsip Ini Membantu Belajar?", "id": "Ciptakan Suasana Positif." },
  { "en": "Bagaimana Mengingat Simbol Mitologi Kuno?", "id": "Hubungkan Dengan Kisah Dewa." },
  { "en": "Apa Itu 'The Spacing Effect'?", "id": "Belajar Berjeda Lebih Baik." },
  { "en": "Apa Lawan Dari 'The Spacing Effect'?", "id": "Belajar Sistem Kebut Semalam." },
  { "en": "Bagaimana Mengingat Aksen Bahasa Asing?", "id": "Tiru Penutur Asli." },
  { "en": "Apa Itu 'The Serial Position Effect'?", "id": "Mengingat Awal Dan Akhir." },
  { "en": "Bagaimana Mengatasi Bagian Tengah Yang Terlupa?", "id": "Beri Perhatian Ekstra." },
  { "en": "Apa Peran Dopamin Dalam Proses Belajar?", "id": "Sebagai Hormon Penghargaan." },
  { "en": "Bagaimana Cara Meningkatkan Hormon Dopamin?", "id": "Tetapkan Tujuan Kecil." },
  { "en": "Apa Itu 'The Dunning-Kruger Effect'?", "id": "Merasa Lebih Tahu." },
  { "en": "Bagaimana Efek Ini Menghambat Belajar?", "id": "Berhenti Belajar Terlalu Cepat." },
  { "en": "Bagaimana Mengingat Karya Seni Terkenal?", "id": "Fokus Pada Detail Unik." },
  { "en": "Apa Itu 'The Fading Affect Bias'?", "id": "Emosi Negatif Cepat Pudar." },
  { "en": "Apa Itu 'The Forgetting Curve'?", "id": "Kurva Lupa Seiring Waktu." },
  { "en": "Siapa Yang Menciptakan Kurva Tersebut?", "id": "Hermann Ebbinghaus Sendiri." },
  { "en": "Bagaimana Mengingat Teori-Teori Psikologi?", "id": "Asosiasikan Dengan Nama Penemu." },
  { "en": "Apa Itu 'The Google Effect'?", "id": "Malas Mengingat Informasi." },
  { "en": "Apa Dampak Negatif Jangka Panjangnya?", "id": "Melemahkan Memori Internal." },
  { "en": "Bagaimana Mengingat Nama-Nama Geografis?", "id": "Cari Asal Usul Nama." },
  { "en": "Apa Itu 'The IKEA Effect'?", "id": "Menghargai Hasil Karya Sendiri." },
  { "en": "Bagaimana Menerapkannya Dalam Belajar?", "id": "Buat Catatan Sendiri." },
  { "en": "Bagaimana Mengingat Undang-Undang Dan Pasal?", "id": "Gunakan Metode Loci." },
  { "en": "Apa Itu 'The Law of Effect'?", "id": "Perilaku Diikuti Konsekuensi." },
  { "en": "Apa Itu 'The Levels-of-Processing Effect'?", "id": "Pemrosesan Mendalam Diingat." },
  { "en": "Bagaimana Mengingat Aliran Filsafat?", "id": "Hubungkan Dengan Tokoh Utama." },
  { "en": "Apa Itu 'The Misinformation Effect'?", "id": "Informasi Salah Merusak Ingatan." },
  { "en": "Apa Itu 'The Modality Effect'?", "id": "Informasi Lisan Diingat Terakhir." },
  { "en": "Bagaimana Mengingat Gaya Arsitektur?", "id": "Perhatikan Ciri Khas Bangunan." },
  { "en": "Apa Itu 'The Negativity Bias'?", "id": "Fokus Pada Hal Negatif." },
  { "en": "Bagaimana Bias Ini Mempengaruhi Belajar?", "id": "Mengingat Kesalahan Lebih Kuat." },
  { "en": "Apa Itu 'The Next-in-Line Effect'?", "id": "Lupa Karena Cemas Tampil." },
  { "en": "Apa Itu 'The Picture Superiority Effect'?", "id": "Gambar Lebih Unggul Dari Teks." },
  { "en": "Apa Itu 'The Pratfall Effect'?", "id": "Kesalahan Membuat Lebih Disukai." },
  { "en": "Bagaimana Mengingat Konsep Pemasaran?", "id": "Gunakan Contoh Iklan." },
  { "en": "Apa Itu 'The Recency Effect'?", "id": "Mengingat Item Paling Akhir." },
  { "en": "Apa Itu 'The Self-Reference Effect'?", "id": "Hubungkan Dengan Diri Sendiri." },
  { "en": "Apa Itu 'The Zeigarnik Effect'?", "id": "Ingat Tugas Belum Selesai." },
  { "en": "Bagaimana Cara Mengingat Urutan Presiden?", "id": "Buat Cerita Atau Lagu." },
  { "en": "Apa Itu 'The Testing Effect'?", "id": "Menguji Diri Memperkuat Ingatan." },
  { "en": "Apa Itu 'The Sleeper Effect'?", "id": "Lupa Sumber Pesan Negatif." },
  { "en": "Bagaimana Mengingat Formasi Bintang?", "id": "Ubah Menjadi Gambar Hewan." },
  { "en": "Apa Itu 'The Spacing Effect'?", "id": "Belajar Berjeda Lebih Baik." },
  { "en": "Apa Itu 'The Suffix Effect'?", "id": "Item Tambahan Mengganggu." },
  { "en": "Bagaimana Mengingat Tanggal Ulang Tahun?", "id": "Hubungkan Dengan Peristiwa." },
  { "en": "Apa Itu 'The Telescoping Effect'?", "id": "Kesalahan Menempatkan Waktu." },
  { "en": "Apa Itu 'The Uncanny Valley'?", "id": "Perasaan Aneh Pada Robot." },
  { "en": "Bagaimana Mengingat Jenis-Jenis Awan?", "id": "Asosiasikan Dengan Bentuk." },
  { "en": "Apa Itu 'The Verbatim Effect'?", "id": "Lupa Kalimat Kata Demi Kata." },
  { "en": "Apa Itu 'The Von Restorff Effect'?", "id": "Item Berbeda Lebih Diingat." },
  { "en": "Bagaimana Mengingat Jenis-Jenis Batuan?", "id": "Kelompokkan Berdasarkan Tekstur." },
  { "en": "Apa Itu 'The Weapon Focus'?", "id": "Fokus Pada Senjata, Lupa Detail." },
  { "en": "Apa Itu 'The Word Length Effect'?", "id": "Kata Pendek Lebih Diingat." },
  { "en": "Bagaimana Mengingat Merek Dagang?", "id": "Fokus Pada Logo." },
  { "en": "Apa Itu 'The Working Memory Model'?", "id": "Model Memori Jangka Pendek." },
  { "en": "Siapa Yang Mengusulkan Model Tersebut?", "id": "Baddeley Dan Hitch." },
  { "en": "Bagaimana Mengingat Urutan Operasi Matematika?", "id": "Gunakan Akronim PEMDAS." },
  { "en": "Apa Itu 'The Yerkes-Dodson Law'?", "id": "Kinerja Dan Gairah." },
  { "en": "Apa Itu 'The Availability Heuristic'?", "id": "Bergantung Pada Ingatan Cepat." },
  { "en": "Bagaimana Mengingat Fase-Fase Bulan?", "id": "Visualisasikan Perubahan Bentuk." },
  { "en": "Apa Itu 'The Anchoring Effect'?", "id": "Terpaku Pada Informasi Pertama." },
  { "en": "Apa Itu 'The Confirmation Bias'?", "id": "Mencari Bukti Yang Mendukung." },
  { "en": "Bagaimana Mengingat Langkah-Langkah Metode Ilmiah?", "id": "Buat Akronim Sederhana." },
  { "en": "Apa Itu 'The Fundamental Attribution Error'?", "id": "Menyalahkan Kepribadian Orang." },
  { "en": "Apa Itu 'The Halo Effect'?", "id": "Satu Sifat Baik Menutupi." },
  { "en": "Apa Itu 'The Just-World Hypothesis'?", "id": "Dunia Dianggap Adil." },
  { "en": "Apa Itu 'The Lake Wobegon Effect'?", "id": "Merasa Di Atas Rata-Rata." },
  { "en": "Apa Itu 'The Ostrich Effect'?", "id": "Menghindari Informasi Negatif." },



        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>
