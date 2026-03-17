# 📡 Akıllı QoS Yönlendirme ve Algoritma Karşılaştırma Paneli

## 📌 Proje Tanımı

Bu proje, **Quality of Service (QoS)** farkındalıklı ağ yönlendirme problemini ele alan bir karar destek ve analiz sistemidir.

Amaç, bir ağ topolojisi üzerinde kaynak–hedef düğümleri arasında; gecikme, güvenilirlik ve maliyet gibi çoklu QoS kriterlerini dikkate alarak en uygun yönlendirme yolunu hesaplamaktır.

Projede farklı optimizasyon ve pekiştirmeli öğrenme algoritmaları aynı problem üzerinde çalıştırılarak karşılaştırmalı analiz yapılabilmektedir.

---

## 🎯 Temel Özellikler

* Çok kriterli QoS tabanlı yönlendirme
* Birden fazla algoritmanın karşılaştırılması
* Tekrarlanabilir sonuçlar için seed kullanımı
* İnteraktif ağ görselleştirmesi
* Web tabanlı kullanıcı arayüzü (Streamlit)

---

## ⚙️ Kullanılan Algoritmalar

Projede aşağıdaki algoritmalar uygulanmıştır:

* **Genetic Algorithm (GA)** → Evrimsel optimizasyon ile rota seçimi
* **Q-Learning** → Pekiştirmeli öğrenme ile yol bulma
* **SARSA** → On-policy öğrenme yaklaşımı
* **Simulated Annealing (SA)** → Stokastik optimizasyon yöntemi

Tüm algoritmalar aynı QoS maliyet fonksiyonunu kullanır. Böylece adil bir karşılaştırma sağlanır.

---

## 📊 QoS Kriterleri

Her rota için aşağıdaki metrikler hesaplanır:

* ⏱ Gecikme (Delay)
* 🛡 Güvenilirlik (Reliability)
* 💰 Kaynak/Maliyet (Resource Cost)

Örnek ağırlıklandırma:

```python
weights = {
    "delay": 0.5,
    "reliability": 0.3,
    "resource": 0.2
}
```

---

## 🧠 Seed (Tekrarlanabilirlik)

```python
import random
import numpy as np

random.seed(42)
np.random.seed(42)
```

Bu sayede:

* Sonuçlar tekrar üretilebilir
* Algoritmalar karşılaştırılabilir
* Deney disiplini korunur

---

## 📂 Proje Klasör Yapısı

```
network_sim_project_v5/
│
├── src/
│   ├── algorithms/
│   ├── experiments/
│   ├── network/
│   ├── web_gui.py
│
├── graph_csv/
│   ├── NodeData.csv
│   ├── EdgeData.csv
│   └── DemandData.csv
│
├── requirements.txt
├── README.md
└── venv/
```

---

## ▶️ Çalıştırma Adımları

### 1️⃣ Sanal Ortam

```bash
python3 -m venv venv
source venv/bin/activate
```

### 2️⃣ Paketler

```bash
pip install -r requirements.txt
```

### 3️⃣ Uygulamayı Başlat

```bash
streamlit run src/web_gui.py
```

Tarayıcı:

```
http://localhost:8501
```

---

## 🖥 Kullanıcı Arayüzü

* 🔍 Analiz → Tek algoritma, tek senaryo
* 📊 Pareto Analizi → Ağırlık varyasyonu
* ⚔️ Kıyaslama → Algoritma performans karşılaştırması

---

## 🎬 Demo ve Sunum

* Streamlit arayüzü ile canlı demo yapılabilir
* Kısa video ile sistem anlatılabilir
* Sunum için uygundur

---

## 📌 Sonuç

Bu proje QoS yönlendirme problemini:

* Algoritmik
* Deneysel
* Görsel

olarak ele alan bütünleşik bir sistem sunmaktadır.

---

## 👥 Geliştiriciler

Bu proje aşağıdaki ekip tarafından geliştirilmiştir:

* Rana Akyüz
* Ferhat Kocaosmanlı
* Sıla Toker
* Hasan Tokpınar
* Zekiye Ilman
* Buse Güvez
* Yaren Deniz Tezcan
* Dheya Aleshawı
