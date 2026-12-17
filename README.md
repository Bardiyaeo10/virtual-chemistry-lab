# VLab — Virtual Chemistry & Physics Laboratory

## About the Project

VLab is a virtual laboratory for learning and exploring chemistry and physics.

In this project, you can work with different laboratory tools, mix virtual materials, study heat energy, and explore basic electricity concepts.

The main goal of VLab is to make learning science easier, more interesting, and more interactive.

## Features

- **Chemistry Lab:** Mix virtual materials and explore simple chemical simulations.
- **Thermal Energy Lab:** Calculate heat energy and temperature changes.
- **Electricity Lab:** Explore voltage, current, resistance, and Ohm's Law.
- **Lab Notebook:** Save your experiment results and export your notes.
- **Modern Interface:** A dark laboratory design with interactive elements.
- **Responsive Design:** Works on different screen sizes.

## Technologies Used

- Python
- Flask
- HTML
- CSS
- JavaScript

## Project Structure

```text
virtual-chemistry-lab/
│
├── app.py
├── chemistry.py
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
│
├── static/
│   ├── app.js
│   └── styles.css
│
├── templates/
│   └── index.html
│
└── tests/
    └── test_chemistry.py
```

## Installation

Follow these steps to run VLab on your computer.

### 1. Clone the Project

```bash
git clone https://github.com/Bardiyaeo10/virtual-chemistry-lab.git
```

### 2. Open the Project Folder

```bash
cd virtual-chemistry-lab
```

### 3. Install the Required Packages

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python app.py
```

Then open your browser and visit:

```text
http://127.0.0.1:5000
```

## Laboratory Sections

### 1. Chemistry Lab

This section lets you mix virtual materials and explore simple chemistry concepts.

### 2. Thermal Energy Lab

This section helps you understand heat energy and calculate temperature changes using scientific formulas.

### 3. Electricity Lab

Here, you can explore the relationship between voltage, current, and resistance using Ohm's Law.

### 4. Lab Notebook

You can keep your experiment results and export your notes as a text file.

## API Endpoints

VLab uses a few simple API endpoints:

| Endpoint | Description |
|---|---|
| `/api/mix` | Runs a virtual mixing simulation |
| `/api/calorimetry` | Calculates heat energy |
| `/api/physics` | Performs basic physics calculations |

## Running Tests

To run the project tests, use:

```bash
python -m unittest discover -s tests -v
```

## Important Notes

VLab is an educational simulation. Its results are designed to help users understand scientific concepts.

The simulations are not a replacement for real laboratory experiments or professional scientific equipment.

## Future Plans

Some features that may be added in future versions:

- A 3D virtual laboratory
- 3D atom and molecule models
- More chemistry simulations
- A virtual microscope
- A bioplastic laboratory
- Bacterial cellulose and EPS simulations
- More tools for saving and analyzing experiment results

## License

This project uses the MIT License.

You can use, copy, and change this project freely. You can also use its code in your own projects, as long as you keep the original license and copyright notice.

## Author

Created by **Bardiya Abbachi**

Built with curiosity and a passion for science.

**VLab — Explore the Unseen.**
