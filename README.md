# 🌟 Quantum Deck

<div align="center">

![iOS](https://img.shields.io/badge/iOS-17.0+-blue.svg)
![Swift](https://img.shields.io/badge/Swift-5.9+-orange.svg)
![SwiftUI](https://img.shields.io/badge/SwiftUI-📱-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

**Un sistema de 40 cartas astrológicas para la toma de decisiones diarias**

*A 40-card astrological system for daily decision-making*

</div>

---

## 📖 Descripción / Description

**Quantum Deck** es una aplicación iOS que combina sabiduría astrológica con planificación diaria. Cada día presenta una carta única basada en la combinación de signos zodiacales, planetas regentes y acciones ejecutivas.

**Quantum Deck** is an iOS app that combines astrological wisdom with daily planning. Each day presents a unique card based on the combination of zodiac signs, ruling planets, and executive actions.

---

## ✨ Características / Features

- 🎴 **40 cartas únicas** - 12 signos × 3 modalidades + 4 cartas especiales
- 🌅 **Carta del día** - Algoritmo basado en el día del año
- 🔄 **Animación 3D flip** - Interacción táctil con las cartas
- 📔 **Diario personal** - Reflexiones matutinas y vespertinas
- 😊 **Mood tracking** - Seguimiento emocional diario
- 🌍 **Bilingüe** - Español e Inglés completo
- 🎨 **Colores elementales** - Fuego, Tierra, Aire, Agua, Espíritu

---

## 🏗️ Arquitectura / Architecture

```
QuantumDeck/
├── QuantumDeckApp.swift          # Entry point
├── Models/
│   └── Card.swift                # Data models (Card, Element, Modality)
├── ViewModels/
│   └── DeckManager.swift         # Business logic & state management
├── Views/
│   ├── ContentView.swift         # Tab navigation
│   ├── TodayView.swift           # Daily card view
│   ├── CardVisualView.swift      # 3D card component
│   ├── DeckView.swift            # Card explorer grid
│   ├── JournalView.swift         # Personal journal
│   └── SettingsView.swift        # App settings
└── Resources/
    └── cards.json                # Complete card database
```

---

## 🎴 Sistema de Cartas / Card System

### Elementos / Elements
| Elemento | Color | Signos |
|----------|-------|--------|
| 🔥 Fuego | `#FF6B35` | Aries, Leo, Sagitario |
| 🌍 Tierra | `#8B4513` | Tauro, Virgo, Capricornio |
| 💨 Aire | `#C0C0C0` | Géminis, Libra, Acuario |
| 💧 Agua | `#4A90E2` | Cáncer, Escorpio, Piscis |
| ✨ Espíritu | `#9B59B6` | Vacío, Eclipse, Solsticio, Equinoccio |

### Modalidades / Modalities
- **Cardinal** - Iniciar, liderar, comenzar
- **Fijo** - Estabilizar, mantener, profundizar
- **Mutable** - Adaptar, transformar, completar

### Cartas Especiales / Special Cards
1. **Void (Luna)** - Rest / Descansar
2. **Eclipse (Rahu)** - Leap / Saltar
3. **Solstice (Sun)** - Culminate / Culminar
4. **Equinox (Earth)** - Balance / Equilibrar

---

## 🚀 Instalación / Installation

### Requisitos / Requirements
- Xcode 15.0+
- iOS 17.0+
- Swift 5.9+

### Pasos / Steps

1. **Clona el repositorio / Clone the repository**
```bash
git clone https://github.com/jribotba7651/Jibaro-Tarot.git
cd Jibaro-Tarot
```

2. **Abre en Xcode / Open in Xcode**
```bash
open QuantumDeck.xcodeproj
```

3. **Selecciona tu dispositivo / Select your device**
   - Simulator o dispositivo físico con iOS 17+

4. **Ejecuta / Run**
   - Presiona `Cmd + R` o el botón Play

---

## 📱 Uso / Usage

### Carta del Día / Daily Card
1. Abre la app cada día
2. Toca la carta para voltearla
3. Lee el significado y la acción del día
4. Escribe tu reflexión en el diario

### Explorar el Deck / Explore the Deck
1. Ve a la pestaña "Deck"
2. Filtra por elemento usando los botones
3. Busca cartas específicas
4. Toca cualquier carta para ver detalles

### Diario / Journal
1. Escribe reflexiones matutinas y vespertinas
2. Registra tu estado de ánimo
3. Revisa entradas anteriores

---

## 🎨 Personalización / Customization

### Temas / Themes
La app soporta tres modos de color:
- **Elemental** - Colores dinámicos según el elemento de la carta
- **Teal** - Color fijo corporativo (#008B8B)
- **Oscuro** - Modo completamente oscuro

### Idioma / Language
Cambia entre Español e Inglés en Ajustes.

---

## 🔮 Filosofía / Philosophy

El Quantum Deck está basado en tres pilares:

1. **Astrología** - Los 12 signos zodiacales y sus cualidades
2. **Planetario** - Los planetas como arquetipos de energía
3. **Acción** - Verbos ejecutivos para guiar el día

Cada carta combina estos tres elementos para crear una guía única y práctica para la toma de decisiones.

---

## 📄 Licencia / License

Este proyecto está bajo la licencia MIT. Ver [LICENSE](LICENSE) para más detalles.

---

## 👨‍💻 Autor / Author

**Juan C** - [@jribotba7651](https://github.com/jribotba7651)

---

## 🙏 Agradecimientos / Acknowledgments

- Inspirado en sistemas tradicionales de tarot y astrología
- Diseñado con amor en Puerto Rico 🇵🇷

---

<div align="center">

**¿Te gusta este proyecto? / Like this project?**

⭐ Dale una estrella / Give it a star ⭐

</div>
