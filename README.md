# Manchester United Transfer Analysis 🏆

A comprehensive data analytics project analyzing Manchester United's current squad performance and identifying potential transfer targets optimized for Ruben Amorim's 3-4-3 tactical system.

## 📊 Project Overview

This project combines football analytics with tactical analysis to evaluate Manchester United's current players and identify suitable transfer targets. Using Python and pandas, I analyzed player performance metrics across multiple positions, focusing on the key roles in Amorim's 3-4-3 formation.

## 🔍 Key Findings

### Current Squad Performance
- **Top Goal Scorer**: Bryan Mbeumo (20 goals)
- **Best Playmaker**: Bruno Fernandes (10 assists)
- **Most Productive**: Bryan Mbeumo (27 goal involvements)

### Transfer Targets Identified
- **Elite Midfielders**: Pierre Højbjerg, João Neves, Hakan Çalhanoğlu
- **Best Wing-Backs**: Maximilian Mittelstädt, Vanderson, Ainsley Maitland-Niles
- **Reference Standard**: Carlos Baleba (Brighton) - defensive midfielder benchmark

## 🔧 Technical Implementation

### Data Sources
- **Primary**: FBref football statistics database (2024-2025 season)
- **Coverage**: European top leagues including Premier League, La Liga, Serie A, Bundesliga, Ligue 1
- **Metrics**: 50+ performance indicators per player

### Analysis Methodology
1. **Data Collection**: Extracted comprehensive player statistics
2. **Squad Analysis**: Filtered and analyzed current Manchester United players  
3. **Position-Specific Filtering**: Created algorithms to identify players suitable for 3-4-3 system
4. **Scoring System**: Developed weighted metrics for different positions
5. **Export Results**: Generated CSV files with top candidates

### Key Metrics Analyzed
- **Midfielders**: Tackles/90, Interceptions/90, Pass completion %, Progressive passes
- **Wing-backs**: Defensive actions, Progressive carries, Key passes, Cross accuracy
- **Overall**: Minutes played (>1800), Age considerations, League competitiveness

## 📁 Project Structure

```
├── man_utd.ipynb              # Main analysis notebook
├── data/
│   ├── man_united_players.csv # Combined current squad + targets
│   ├── Midfielders.csv        # Elite midfielder analysis
│   ├── WingBack.csv          # Wing-back candidates
│   └── baleba.csv            # Reference player metrics
├── README.md                 # Project documentation
└── requirements.txt          # Python dependencies
```

## 🚀 Installation & Usage

### Prerequisites
```bash
# Clone the repository
git clone https://github.com/yourusername/manchester-united-transfer-analysis
cd manchester-united-transfer-analysis

# Install dependencies
pip install -r requirements.txt
```

### Running the Analysis
1. Open `man_utd.ipynb` in Jupyter Notebook
2. Run all cells sequentially
3. Results will be exported to CSV files in the project directory

## 🏈 Tactical Analysis

### 3-4-3 System Requirements
**Midfielders**: Must be defensively solid, press-resistant with good engine and above-average passing
**Wing-backs**: Require big engine, crossing ability, and defensive solidity
**Reference Point**: Carlos Baleba's metrics used as benchmark for defensive midfielders

### Performance Thresholds
- **Defensive**: >2.5 tackles/90, >1.5 interceptions/90
- **Attacking**: >0.7 key passes/90, >85% pass completion
- **Physical**: >1800 minutes played, >900 carries per season

## 📈 Results Summary

The analysis identified **Pierre Højbjerg** and **João Neves** as top midfielder targets, with **Maximilian Mittelstädt** leading wing-back candidates. Current squad analysis shows Bruno Fernandes as the most complete midfielder, while highlighting areas for tactical improvement.

## 🛠️ Technologies Used

- **Python 3.13.7**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computations
- **Jupyter Notebook** - Interactive development environment

## 📊 Future Enhancements

- Integrate expected goals (xG) and expected assists (xA) models
- Add injury history and contract situation analysis
- Implement age-value optimization algorithms
- Create interactive visualizations with plotly
- Expand to include goalkeeper and center-back analysis

## 👨‍💻 Author

SARANG S WARRIER
Data Analytics Student | Football Enthusiast  
[LinkedIn](https://www.linkedin.com/in/sarangswarrier/) | [GitHub](https://github.com/sarangswarrierr)

---

*This project demonstrates proficiency in data analysis, Python programming, and sports analytics - key skills for modern football operations and data science roles.*
