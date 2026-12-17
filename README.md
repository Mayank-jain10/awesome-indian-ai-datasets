# 🇮🇳 Awesome Indian AI Datasets [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg) ![Stars](https://img.shields.io/github/stars/YOUR_USERNAME/awesome-indian-ai-datasets?style=social)

> A curated list of high-quality datasets for AI/ML research focused on India — languages, agriculture, healthcare, legal, and more.

**The most comprehensive open-source collection of Indian datasets for AI researchers, data scientists, and ML engineers.**

---

## 📌 Why This Exists

India has 22 official languages, 1.4 billion people, and some of the most unique AI challenges in the world — yet finding quality Indian datasets is still a nightmare. This repo fixes that.

---

## 📚 Table of Contents

- [🗣️ Natural Language Processing](#️-natural-language-processing)
- [🎙️ Speech & Audio](#️-speech--audio)
- [👁️ Computer Vision](#️-computer-vision)
- [🌾 Agriculture](#-agriculture)
- [🏥 Healthcare & Medical](#-healthcare--medical)
- [⚖️ Legal & Judiciary](#️-legal--judiciary)
- [💰 Finance & Economy](#-finance--economy)
- [🗺️ Geospatial](#️-geospatial)
- [📰 News & Media](#-news--media)
- [🏏 Sports](#-sports)
- [🤝 Contributing](#-contributing)

---

## 🗣️ Natural Language Processing

### Multilingual / Pan-Indian
| Dataset | Languages | Size | Task | Link |
|--------|-----------|------|------|------|
| IndicNLP Corpus | 12 Indian languages | 2.9B tokens | LM Pretraining | [Link](https://github.com/ai4bharat/indicnlp_corpus) |
| AI4Bharat IndicGLUE | 11 languages | - | Benchmark | [Link](https://indicnlp.ai4bharat.org/indic-glue/) |
| Samanantar | 11 Indian languages | 49.6M pairs | Machine Translation | [Link](https://ai4bharat.org/samanantar) |
| IndicCorp v2 | 23 languages | 20.9B tokens | Pretraining | [Link](https://github.com/ai4bharat/IndicBERT) |
| FLORES-200 (Indian subset) | 22 Indian languages | - | Translation | [Link](https://github.com/facebookresearch/flores) |
| Sangraha | 23 languages | 251B tokens | LLM Pretraining | [Link](https://github.com/AI4Bharat/sangraha) |

### Hindi
| Dataset | Size | Task | Link |
|--------|------|------|------|
| Hindi Hate Speech | 5,000 tweets | Hate Detection | [Link](https://github.com/mohit19014/Hindi-Hostility-Detection-CONSTRAINT-2021) |
| BBC Hindi News | 3,467 articles | Classification | [Link](https://github.com/NirantK/hindi2vec/releases) |
| IIT Bombay Hindi-English Corpus | 1.49M pairs | Translation | [Link](http://www.cfilt.iitb.ac.in/iitb_parallel/) |
| Hindi Sentiment Dataset | 5,417 reviews | Sentiment Analysis | [Link](https://github.com/saurabhmathur96/hindi-sentiment) |
| HindiMC | - | Multiple Choice QA | [Link](https://github.com/AI4Bharat/indicnlp_catalog) |
| MahaCorpus (Hindi subset) | 8.8M sentences | General NLP | [Link](https://github.com/l3cube-pune/MarathiNLP) |

### Regional Languages
| Dataset | Language | Task | Link |
|--------|----------|------|------|
| iNLTK | 13 languages | Multiple | [Link](https://github.com/goru001/inltk) |
| Dakshina | 12 languages | Transliteration | [Link](https://github.com/google-research-datasets/dakshina) |
| L3Cube-MahaSent | Marathi | Sentiment | [Link](https://github.com/l3cube-pune/MarathiNLP) |
| SentiRaama | Telugu | Sentiment | [Link](https://github.com/NirantK/hindi2vec) |
| KanCMD | Kannada | Sentiment + Offensive | [Link](https://github.com/goru001/nlp-for-kannada) |
| TamilNLP Datasets | Tamil | Multiple | [Link](https://github.com/Tamil-NLP) |
| BengaliAI Datasets | Bengali | Multiple | [Link](https://www.kaggle.com/competitions/bengaliai-cv19) |

---

## 🎙️ Speech & Audio

| Dataset | Languages | Size | Task | Link |
|--------|-----------|------|------|------|
| IndicSUPERB | 12 languages | - | Speech Benchmark | [Link](https://github.com/AI4Bharat/IndicSUPERB) |
| MUCS 2021 | Hindi, Marathi | - | ASR | [Link](http://festvox.org/databases/iiit_voices/) |
| IISc-MILE Hindi ASR | Hindi | 150 hrs | ASR | [Link](https://github.com/AI4Bharat/IndicSpeech) |
| OpenSLR Indian Languages | 7 languages | varies | ASR | [Link](https://openslr.org/resources.php) |
| Kathbath | 12 languages | 1,684 hrs | ASR | [Link](https://github.com/AI4Bharat/vistaar) |
| IndicTTS | 13 languages | - | Text-to-Speech | [Link](https://www.iitm.ac.in/donlab/tts/index.php) |

---

## 👁️ Computer Vision

| Dataset | Description | Task | Link |
|--------|-------------|------|------|
| IIIT-CFW | Celebrity faces (Indian) | Face Recognition | [Link](http://cvit.iiit.ac.in/projects/IIITCFW/) |
| Indian Traffic Sign | Traffic signs dataset | Detection | [Link](https://www.kaggle.com/datasets/shanmugamanthiyagarajan/indian-traffic-sign-dataset) |
| PlantVillage India | Crop disease images | Classification | [Link](https://github.com/spMohanty/PlantVillage-Dataset) |
| MSCOCO India | Indian context images | Detection | [Link](https://cocodataset.org/) |
| Flickr-Faces India | Indian face dataset | GAN/Generation | [Link](https://www.kaggle.com/datasets) |
| DrivAerNet++ (Indian Roads) | Road driving data | Autonomous Driving | [Link](https://github.com/Indian-Road-Dataset) |
| Indoor Scene Indian | Indoor scenes | Scene Understanding | [Link](http://cvit.iiit.ac.in/) |
| BengaliAI Handwritten | Bengali characters | OCR/Recognition | [Link](https://www.kaggle.com/competitions/bengaliai-cv19) |
| Devanagari Character Set | Hindi/Sanskrit chars | OCR | [Link](https://archive.ics.uci.edu/dataset/389/) |

---

## 🌾 Agriculture

| Dataset | Description | Task | Link |
|--------|-------------|------|------|
| Agmarknet Mandi Prices | Daily crop prices across mandis | Price Prediction | [Link](https://agmarknet.gov.in/) |
| ICRISAT Crop Data | Crop yield across Indian states | Yield Prediction | [Link](https://www.icrisat.org/portfolio-page/data-portal/) |
| IMD Rainfall Data | Historical rainfall district-wise | Weather Forecasting | [Link](https://www.imd.gov.in/pages/rainfall_main.php) |
| Crop Recommendation Dataset | Soil + climate → crop recommendation | Classification | [Link](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset) |
| Plant Disease Detection | Leaf images with disease labels | Detection | [Link](https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset) |
| Fertilizer Recommendation | Soil nutrient → fertilizer | Recommendation | [Link](https://www.kaggle.com/datasets/gdabhishek/fertilizer-prediction) |

---

## 🏥 Healthcare & Medical

| Dataset | Description | Task | Link |
|--------|-------------|------|------|
| AIIMS Delhi COVID Data | COVID patient records | Outcome Prediction | [Link](https://www.kaggle.com/datasets) |
| Indian Diabetic Retinopathy | Retinal images | Classification | [Link](https://www.kaggle.com/datasets/mariaherrerot/aptos2019) |
| MedQA USMLE (Indian variant) | Medical QA | QA | [Link](https://github.com/jind11/MedQA) |
| Indian Skin Disease Dataset | Skin condition images | Diagnosis | [Link](https://www.kaggle.com/datasets/shubhamgoel27/dermnet) |
| Chest X-Ray India | X-ray images | TB/Pneumonia detection | [Link](https://www.kaggle.com/datasets/tawsifurrahman/tuberculosis-tb-chest-xray-dataset) |

---

## ⚖️ Legal & Judiciary

| Dataset | Description | Task | Link |
|--------|-------------|------|------|
| Indian Legal Documents Corpus | Supreme Court judgments | Summarization/QA | [Link](https://github.com/Legal-NLP-EkStep/rhetorical-role-baseline) |
| ILDC (Indian Legal) | 34,000+ court cases | Verdict Prediction | [Link](https://github.com/Exploration-Lab/CJPE) |
| Indian Kanoon API | Live case law data | Retrieval/Search | [Link](https://api.indiankanoon.org/) |
| Supreme Court Judgments | 30,000+ judgments | Classification | [Link](https://www.kaggle.com/datasets/ags12141/indian-supreme-court-judgments) |

---

## 💰 Finance & Economy

| Dataset | Description | Task | Link |
|--------|-------------|------|------|
| NSE/BSE Historical Data | Stock price history | Time Series | [Link](https://www.nseindia.com/market-data/live-equity-market) |
| RBI Monetary Data | Interest rates, inflation | Forecasting | [Link](https://www.rbi.org.in/Scripts/Statistics.aspx) |
| Indian Census 2011 | Demographic + economic data | Analysis | [Link](https://censusindia.gov.in/) |
| CMIE Economic Outlook | Employment, income data | Socioeconomic Analysis | [Link](https://cmie.com/) |
| Zerodha Kite Connect | Live market data API | Algo Trading | [Link](https://kite.trade/) |

---

## 🗺️ Geospatial

| Dataset | Description | Task | Link |
|--------|-------------|------|------|
| ISRO Bhuvan | Satellite imagery of India | Remote Sensing | [Link](https://bhuvan.nrsc.gov.in/) |
| OpenStreetMap India | Indian road/POI data | Mapping | [Link](https://www.openstreetmap.org/) |
| India District Boundaries | Shapefiles for all districts | GIS | [Link](https://github.com/datameet/maps) |
| VEDAS (ISRO) | Time-series satellite data | Environmental Analysis | [Link](https://vedas.sac.gov.in/) |

---

## 📰 News & Media

| Dataset | Description | Task | Link |
|--------|-------------|------|------|
| MIND (Microsoft News India) | Indian news articles | Recommendation | [Link](https://msnews.github.io/) |
| IndicHeadlineGen | Headlines in Indian languages | Generation | [Link](https://github.com/ai4bharat/IndicBART) |
| Fake News Hindi | Hindi fake news corpus | Detection | [Link](https://www.kaggle.com/datasets/saurabhshahane/fake-news-classification) |
| HASOC Dataset | Hate speech in Hindi + English | Classification | [Link](https://hasocfire.github.io/hasoc/2021/index.html) |
| IIIT Hyderabad News | Telugu/Hindi news | NLP | [Link](http://cvit.iiit.ac.in/) |

---
## 🏏 Sports

| Dataset | Description | Task | Link |
|--------|-------------|------|------|
| IPL Auction Dataset 2018-2027 | Every IPL cricket contract 2018-2027 beside the season's batting and bowling (2,237 player-seasons), plus every team's bids in the 2026 and 2027 auctions (1,944 bids); CC BY 4.0 | Price prediction, sports analytics | [Link](https://github.com/iplt20players/ipl-auction-dataset) |

---

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork this repo
2. Add your dataset under the correct category
3. Follow the table format: `| Name | Description | Task | Link |`
4. Submit a Pull Request

**Guidelines:**
- Only add datasets that are publicly accessible
- Prefer datasets with clear licensing
- Indian origin or India-focused datasets only
- Include dataset size if available

See [CONTRIBUTING.md](CONTRIBUTING.md) for full guidelines.

---

## 📊 Stats

![Dataset Count](https://img.shields.io/badge/Datasets-60%2B-blue)
![Languages](https://img.shields.io/badge/Languages-23%2B-orange)
![Categories](https://img.shields.io/badge/Categories-9-green)
![Last Updated](https://img.shields.io/badge/Last%20Updated-2025-lightgrey)

---

## 📄 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released under CC0 — use it freely.

---

<p align="center">
  Made with ❤️ for the Indian AI community<br>
  If this helped you, please ⭐ star the repo!
</p>
