# Multi-Agent Translation System with Vectorial Distance Analysis

## Overview
This project implements a 4-agent AI system using Google Gemini that demonstrates semantic drift through a chain of translations (English → French → Hebrew → English). It calculates vectorial distances between input and output sentences to measure how much meaning is lost or changed through the translation chain.

## Architecture

### Agent 1: English → French AI Translator
AI agent using Google Gemini to translate English sentences to French with professional translation prompts.

### Agent 2: French → Hebrew AI Translator
AI agent using Google Gemini to translate French sentences to Hebrew with professional translation prompts.

### Agent 3: Hebrew → English AI Translator
AI agent using Google Gemini to translate Hebrew sentences back to English with professional translation prompts.

### Agent 4: Orchestrator
- Generates random 15-word English sentences
- Coordinates the translation chain through Agents 1, 2, and 3
- Returns both the original input and final output sentences

## Features

✅ **Translation Chain**: EN → FR → HE → EN
✅ **Vectorial Distance Calculation**: Uses sentence embeddings (sentence-transformers) to measure semantic similarity
✅ **CSV Logging**: Saves all input/output sentences and distances to `results/results.csv`
✅ **Visualization**: Generates graphs showing distance evolution with mean and variance
✅ **Smart Stopping**: Runs for 100 iterations OR until distance > 0.5

## Installation

1. **Get FREE Google Gemini API Key:**
   - Visit [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
   - Sign in with your Google account
   - Click "Create API Key"
   - Copy the API key
   - **No credit card required!** Completely free!

2. **Set up environment variables:**
   ```bash
   # Create .env file from template
   cp .env.example .env

   # Edit .env and add your API key
   # GEMINI_API_KEY=your-actual-api-key-here
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Run the Full System
```bash
python translation_agents.py
```

This will:
- Run up to 100 iterations (or until vectorial distance > 0.5)
- Save results to `results/results_TIMESTAMP.csv`
- Generate visualization graph at `results/distance_graph_TIMESTAMP.png`
- Display statistics (mean, variance, min, max distances)

**Custom Stopping Threshold:**

You can customize the stopping threshold by modifying the `main()` call in the script:
```python
if __name__ == "__main__":
    main(stopping_threshold=0.7)  # Use 0.7 instead of default 0.5
```

### Run Quick Test
```bash
python test_agents.py
```

This runs a single iteration to verify all systems are working correctly.

## Output Files

### results/results_TIMESTAMP.csv
Contains three columns:
- `input_sentence`: Original randomly generated English sentence
- `output_sentence`: Final English sentence after translation chain
- `vectorial_distance`: Cosine distance between input and output (0 = identical, 1 = completely different)

Each run creates a new CSV file with a unique timestamp (format: YYYYMMDD_HHMMSS).

### results/distance_graph_TIMESTAMP.png
Visualization showing:
- Line plot of vectorial distances by iteration
- Mean distance (red dashed line)
- Variance visualization (shaded area)
- Stopping threshold value
- Statistics summary in title

Each run creates a new graph file with a unique timestamp (format: YYYYMMDD_HHMMSS).

## How It Works

### 1. Sentence Generation
Agent 4 creates random 15-word English sentences using a vocabulary of subjects, verbs, objects, adjectives, and connectors.

### 2. Translation Chain
```
English sentence
    ↓ (Agent 1)
French sentence
    ↓ (Agent 2)
Hebrew sentence
    ↓ (Agent 3)
English sentence (output)
```

### 3. Vectorial Distance Calculation
- Uses the `sentence-transformers` library with the 'all-MiniLM-L6-v2' model
- Generates embeddings for both input and output sentences
- Calculates cosine distance: `distance = 1 - cosine_similarity`
- Distance ranges from 0 (identical meaning) to 1 (completely different)

### 4. Results Analysis
- Tracks all distances in a list
- Calculates mean and variance
- Generates visualization
- Saves comprehensive CSV log

## Example Output

```
### ITERATION 1 ###
================================================================================
INPUT: The cat thinks quickly wonderful stories when with friends when in the city in the
Agent 1 (EN→FR): The cat thinks quickly wonderful stories when with... → Le chat pense rapidement à des histoires merveille...
Agent 2 (FR→HE): Le chat pense rapidement à des histoires merveille... → החתול חושב במהירות על סיפורים נפלאים כשהוא עם חברי...
Agent 3 (HE→EN): החתול חושב במהירות על סיפורים נפלאים כשהוא עם חברי... → The cat quickly thinks of wonderful stories when h...
OUTPUT: The cat quickly thinks of wonderful stories when he is with friends, when he is in town.
================================================================================
Vectorial Distance: 0.0778
```

## Statistics Example

```
Starting translation loop...
Will run for 100 iterations or until vectorial distance > 0.5

Statistics:
  Mean Distance: 0.1234
  Variance: 0.0045
  Std Deviation: 0.0671
  Min Distance: 0.0234
  Max Distance: 0.3456
```

The graph title will display: `Mean: 0.1234 | Variance: 0.0045 | Stopping Threshold: 0.50`

## Dependencies

- `google-generativeai`: Google Gemini AI API client
- `sentence-transformers`: Sentence embedding models
- `numpy`: Numerical computations
- `matplotlib`: Data visualization
- `python-dotenv`: Environment variable management
- `torch`: PyTorch backend for transformers (auto-installed)

## Notes

- **100% FREE**: Google Gemini API is completely free with generous limits
- **Free Tier Limits**: 15 requests/minute, 1,500 requests/day
- **Rate Limiting**: 1s delay between API calls (adjusted for free tier)
- **Model Used**: Gemini Pro (gemini-pro)
- **No Credit Card**: Setup requires no payment information
- **First Run**: Downloads the sentence-transformers model (~80MB)
- **Results**: Automatically creates results folder and timestamped files
- **API Key Security**: Never commit your `.env` file to git (already in .gitignore)

## Stopping Conditions

The system stops when:
1. 100 iterations are completed, OR
2. Vectorial distance exceeds the stopping threshold (default: 0.5, configurable)

The stopping threshold is displayed in the graph title alongside mean and variance statistics.

## Author

Turing Machine Agents Project - L13
