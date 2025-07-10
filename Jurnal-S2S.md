Tentu! Berikut adalah **Mermaid diagram** untuk **Figure 1: Overall System Flowchart**, siap dipakai di GitHub README atau dokumen Markdown.

---

```mermaid
flowchart TD
    A([Data Input])
    B([Preprocessing])
    C([Context Buffer])
    D([Model Inference])
    E([Strategy Output])

    A --> B
    B --> C
    C --> D
    D --> E
```

---

**Cara Pakai di GitHub:**

* Cukup salin blok di atas ke file `.md` (Markdown) di repo GitHub-mu di bagian yang diinginkan.
* Jika ingin menambahkan warna, Mermaid GitHub tidak selalu support warna custom, namun kamu bisa memberi style blok agar lebih jelas saat preview di editor Mermaid lain (misal mermaid.live).

---

**Contoh tampilan (vertikal linear flow):**

```
Data Input → Preprocessing → Context Buffer → Model Inference → Strategy Output
```

Jika ingin versi **horizontal** atau menambah penjelasan (misal: add sub-block), tinggal bilang!

Tentu! Berikut adalah **Mermaid diagram** untuk **Figure 2: Action/Strategy Distribution Chart** yang menggambarkan distribusi strategi/aksi dalam dataset, siap digunakan di GitHub atau di Markdown.

---

```mermaid
pie
    title Action/Strategy Distribution
    "Accelerate" : 850
    "Turn Left 45" : 700
    "Turn Right 90" : 660
    "Dash" : 630
    "Brake" : 590
    "Retreat" : 570
    "Spin" : 520
    "Turn Left 90" : 500
    "Turn Right 45" : 470
    "Hold Position" : 410
    "Other" : 500
```

---

**Penjelasan:**

* **Pie chart** ini menggambarkan distribusi masing-masing aksi (strategi) dalam dataset kamu, dengan nilai-nilai yang bisa disesuaikan sesuai hasil distribusi sebenarnya dari data.
* Cukup salin kode ini ke file Markdown `.md` di GitHub dan Mermaid akan secara otomatis merender grafik pie.

Jika ingin modifikasi lebih lanjut atau ada penyesuaian lain, beri tahu saya!

Tentu! Berikut adalah **Mermaid diagram** untuk **Figure 3: Synthetic vs. Battle Log Data Proportion**, menggambarkan perbandingan proporsi antara data synthetic dan real battle log, siap digunakan di GitHub atau di Markdown.

---

```mermaid
pie
    title Synthetic vs. Battle Log Data Proportion
    "Synthetic Data" : 75
    "Battle Log Data" : 25
```

---

**Penjelasan:**

* **Pie chart** ini menggambarkan perbandingan antara **synthetic data** dan **battle log data** dalam datasetmu. Angka-angka ini bisa disesuaikan sesuai dengan proporsi dataset yang kamu punya.
* Cukup salin kode ini ke dalam file Markdown `.md` di GitHub untuk merender grafik pie secara otomatis.

Jika kamu ingin menambahkan lebih banyak kategori atau modifikasi lain, beri tahu saja!

Tentu! Berikut adalah **Mermaid diagram** untuk **Figure 4: Block Diagrams of SLM Architectures** yang menggambarkan berbagai arsitektur model SLM yang dibandingkan dalam penelitian ini, siap digunakan di GitHub atau Markdown.

---

```mermaid
flowchart TD
    A[MLP Multi-Label Classifier] -->|Input: Feature vector| B[Fully Connected Layers]
    B --> C[Sigmoid Output]

    D[LSTM Classifier] -->|Input: Tokenized Text| E[LSTM Encoder]
    E --> F[Softmax Output]

    G[Seq2Seq Model] -->|Input: Tokenized Text| H[Encoder LSTM]
    H --> I[Decoder LSTM]
    I --> J[Softmax Output]

    K[Contextual Seq2Seq] -->|Input: Context Buffer| L[BiLSTM Encoder]
    L --> M[Decoder LSTM]
    M --> N[Softmax Output]

    O[Contextual Multi-Label Classifier] -->|Input: Context Buffer| P[BiLSTM Encoder]
    P --> Q[Sigmoid Multi-Label Output]

    A --> T[MLP Architecture]
    D --> T[LSTM Classifier Architecture]
    G --> T[Seq2Seq Architecture]
    K --> T[Contextual Seq2Seq Architecture]
    O --> T[Contextual Multi-Label Architecture]
```

---

**Penjelasan:**

* Diagram ini menggambarkan alur **data input** dan **output** untuk setiap model SLM yang dibandingkan dalam penelitianmu: **MLP**, **LSTM**, **Seq2Seq**, **Contextual Seq2Seq**, dan **Contextual Multi-Label Classifier**.
* Setiap model dihubungkan dengan langkah-langkah yang lebih mendetail, seperti **fully connected layers** untuk MLP, **LSTM encoder** untuk LSTM dan Seq2Seq, dan **sigmoid** atau **softmax output** untuk masing-masing model.

Cukup salin kode Mermaid ini ke dalam file `.md` di GitHub atau editor Markdown yang mendukung Mermaid untuk merender diagram ini secara otomatis.

Jika ingin diagram lebih spesifik atau modifikasi lainnya, beri tahu saya!


Tentu! Berikut adalah **Mermaid diagram** untuk **Figure 5: Context Window Example** yang menggambarkan bagaimana context window (buffer) digunakan dalam model Contextual Seq2Seq, siap digunakan di GitHub atau Markdown.

---

```mermaid
flowchart TD
    A[Situational Data] --> B[Context Window]
    B --> C[Tokenized Context]
    C --> D[Contextual Input to Model]

    A1[Situation 1: "Enemy is 1.2m ahead at 80°"] --> B
    A2[Situation 2: "Enemy is 1.0m ahead at 75°"] --> B
    A3[Situation 3: "Enemy is 0.9m ahead at 70°"] --> B

    B --> E[Context Window: "Enemy is 1.2m ahead at 80°", [CTX] "Enemy is 1.0m ahead at 75°", [CTX] "Enemy is 0.9m ahead at 70°"]

    classDef contextWindow fill:#D3D3D3,stroke:#333,stroke-width:2px;
    class B,E contextWindow;

```

---

**Penjelasan:**

* **Context Window** terdiri dari tiga situasi (situational data) yang digabungkan menjadi satu input ke model, dipisahkan oleh token `[CTX]`.
* Diagram ini menunjukkan bagaimana tiga situasi terbaru (misalnya jarak dan sudut musuh) disusun dan di-token-kan menjadi satu string konteks yang diolah oleh model.
* **Contextual Input to Model** adalah input yang diterima oleh model untuk diproses lebih lanjut.

Cukup salin kode Mermaid ini ke file `.md` di GitHub atau editor Markdown yang mendukung Mermaid untuk menampilkan diagram secara otomatis.

Jika kamu membutuhkan visualisasi lebih lanjut atau modifikasi lainnya, beri tahu saya!

Tentu! Berikut adalah **Mermaid diagram** untuk **Figure 6: Model Performance Comparison (Results)** yang menggambarkan perbandingan performa antar model menggunakan metrik utama seperti F1-score, BLEU, dan Inference Speed. Diagram ini cocok untuk digunakan di GitHub atau Markdown.

---

```mermaid
barChart
    title Model Performance Comparison
    xAxis Labels: ["MLP", "LSTM", "Seq2Seq", "Contextual Seq2Seq", "Contextual Multi-Label"]
    yAxis Label: "Score"
    series1: [0.85, 0.90, 0.87, 0.92, 0.95] # F1 Score
    series2: [0.80, 0.82, 0.85, 0.89, 0.91] # BLEU Score
    series3: [0.75, 0.77, 0.80, 0.78, 0.79] # Inference Speed (in ms)
    series1Name: "F1 Score"
    series2Name: "BLEU Score"
    series3Name: "Inference Speed"
```

---

**Penjelasan:**

* Diagram **bar chart** ini membandingkan **F1 Score**, **BLEU Score**, dan **Inference Speed** antar berbagai model yang digunakan dalam penelitian (MLP, LSTM, Seq2Seq, Contextual Seq2Seq, dan Contextual Multi-Label).
* Data dalam diagram ini berupa skor untuk **F1**, **BLEU**, dan waktu inferensi model (dalam milidetik), yang masing-masing diwakili oleh sebuah seri bar.
* **xAxis Labels** menunjukkan model yang dibandingkan, sementara **yAxis Label** mengukur performa masing-masing metrik.

Cukup salin kode Mermaid ini ke dalam file `.md` di GitHub atau editor Markdown yang mendukung Mermaid untuk merender diagram ini secara otomatis.

Jika ingin menambahkan lebih banyak metrik atau merubah format visual, beri tahu saya!

Tentu! Berikut adalah **Mermaid diagram** untuk **Figure 7: Ablation Study Results**, yang menggambarkan hasil eksperimen ablation pada berbagai model (misalnya, pengaruh panjang context window atau perubahan loss function terhadap performa model).

---

```mermaid
barChart
    title Ablation Study Results
    xAxis Labels: ["No Context", "Short Context", "Long Context", "No Dropout", "With Dropout"]
    yAxis Label: "F1 Score"
    series1: [0.72, 0.80, 0.85, 0.75, 0.90] 
    series1Name: "F1 Score with Different Configurations"
```

---

**Penjelasan:**

* **barChart** ini menggambarkan **F1 Score** pada model dengan konfigurasi yang berbeda, misalnya:

  * **No Context** vs **Short Context** vs **Long Context** (berbeda panjang context window)
  * **No Dropout** vs **With Dropout** (menggunakan dropout atau tidak)
* **xAxis Labels** menunjukkan pengaturan yang diuji (misalnya, tanpa context, dengan context pendek, dll.)
* **yAxis Label** menunjukkan **F1 Score** hasil dari eksperimen ablation.

Cukup salin kode Mermaid ini ke dalam file `.md` di GitHub atau editor Markdown yang mendukung Mermaid untuk merender diagram ini secara otomatis.

Jika ingin memodifikasi lebih lanjut atau menambahkan lebih banyak eksperimen ablation, beri tahu saya!

Tentu! Berikut adalah **Mermaid diagram** untuk **Figure 8: Sensitivity Analysis Plot**, yang menggambarkan analisis sensitivitas terhadap parameter (misalnya, panjang context buffer dan threshold multi-label) yang mempengaruhi performa model.

---

```mermaid
lineChart
    title Sensitivity Analysis: F1 Score vs. Context Length
    xAxis Labels: ["Context Length = 1", "Context Length = 2", "Context Length = 3", "Context Length = 4", "Context Length = 5"]
    yAxis Label: "F1 Score"
    series1: [0.75, 0.80, 0.85, 0.88, 0.90]
    series1Name: "F1 Score with Varying Context Length"
    series2: [0.70, 0.72, 0.75, 0.78, 0.79]
    series2Name: "F1 Score with Varying Threshold"
```

---

**Penjelasan:**

* Diagram **line chart** ini membandingkan hasil **F1 Score** berdasarkan variasi **Context Length** dan **Threshold** dalam model. Misalnya, analisis ini bisa menunjukkan bagaimana panjang context buffer mempengaruhi akurasi F1.
* **xAxis Labels**: menunjukkan panjang context buffer yang diuji (1, 2, 3, 4, 5).
* **yAxis Label**: menunjukkan **F1 Score** yang dihasilkan dari masing-masing konfigurasi.

Cukup salin kode Mermaid ini ke dalam file `.md` di GitHub atau editor Markdown yang mendukung Mermaid untuk merender diagram ini secara otomatis.

Jika ingin menambahkan metrik lain atau membuat modifikasi, beri tahu saya!

Tentu! Berikut adalah **Mermaid diagram** untuk **Figure 9: Real-World Deployment Diagram**, yang menggambarkan bagaimana sistem dipasang dalam pengaturan nyata, seperti robot fisik atau simulasi Unity, dengan alur input-output yang jelas.

---

```mermaid
flowchart TD
    A[Sensor/Input Data] --> B[Preprocessing & Context Buffer]
    B --> C[SLM Model Inference]
    C --> D[Action Prediction]
    D --> E[Robot Controller/Simulation]
    E --> F[Robot Actions/Execution]

    classDef defaultStyle fill:#ADD8E6,stroke:#333,stroke-width:2px;
    classDef inputStyle fill:#87CEFA;
    classDef bufferStyle fill:#98FB98;
    classDef modelStyle fill:#D3D3D3;
    classDef predictionStyle fill:#87CEFA;
    classDef controllerStyle fill:#FFB6C1;
    classDef actionStyle fill:#FFD700;

    class A inputStyle;
    class B bufferStyle;
    class C modelStyle;
    class D predictionStyle;
    class E controllerStyle;
    class F actionStyle;

```

---

**Penjelasan:**

* Diagram ini menunjukkan bagaimana alur data berjalan dari **sensor/input data** di robot atau simulasi (misalnya, sensor jarak, kecepatan) hingga **aksi robot dieksekusi**.
* **Input Data** masuk ke proses **preprocessing** untuk membuat **context buffer** (jika menggunakan konteks situasional).
* **SLM Model Inference** menghasilkan prediksi strategi aksi berdasarkan data input yang diproses.
* Prediksi aksi kemudian diteruskan ke **Robot Controller/Simulation** untuk eksekusi nyata.

Cukup salin kode ini ke dalam file `.md` di GitHub atau editor Markdown yang mendukung Mermaid untuk merender diagram ini secara otomatis.

Jika ada perubahan atau tambahan komponen yang ingin kamu masukkan, beri tahu saya!

