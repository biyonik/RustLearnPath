# 🦀 Rust Learn Path

Rust programlama dilini derinlemesine, sistematik ve gerçekten anlayarak öğrenmek için oluşturulmuş bir Cargo Workspace deposudur.

Amaç sadece syntax öğrenmek değil; Rust’un ownership modeli, bellek güvenliği, düşünce biçimi ve gerçek dünya kullanımını kavramaktır.

## 🎯 Hedefler

- Rust temellerini ve ileri konuları adım adım öğrenmek
- Ownership, Borrowing ve Lifetimes konularını gerçekten anlamak
- Compiler hatalarını okuyabilen bir Rust geliştiricisi olmak
- Async Rust, design patterns ve gerçek projelerle pratik yapmak
- Temiz ve profesyonel Rust projeleri yazabilmek

## 🏗️ Repository Yapısı
```
Rust-Learn-Path/
├─ Cargo.toml
├─ README.md
├─ .gitignore
├─ .editorconfig
├─ rustfmt.toml
│
├─ fundamentals/
│  ├─ ownership/
│  ├─ borrowing/
│  └─ lifetimes/
│
├─ async/
│  ├─ tokio-basics/
│  └─ async-streams/
│
├─ patterns/
│  ├─ builder/
│  └─ newtype/
│
├─ projects/
│  ├─ cli-tool/
│  └─ web-api/
```
Her alt klasör bağımsız bir Rust crate’tir ve tek bir konuya odaklanır.

## 🧠 Öğrenme Yaklaşımı

- Tek crate = tek konu
- Bilinçli hata yap, compiler mesajını oku
- “Nasıl çalışıyor?” sorusunu sor
- Ezber yok, kopyala-yapıştır yok
- Küçük ama derin örnekler

## 🚀 Kullanım

Tüm workspace’i build etmek:
cargo build

Testleri çalıştırmak:
cargo test

Belirli bir crate’i çalıştırmak:
cargo run -p ownership

Kod formatlama:
cargo fmt

Lint:
cargo clippy

## ⚙️ Teknik Detaylar

- Rust Edition: 2021
- Cargo Workspace (resolver = "2")
- Ortak rustfmt ve editorconfig
- target/ klasörleri gitignore ile hariç tutulur
