# CSE425 Neural Network Project

## Project Structure

```
notebook/
├── Task_1.ipynb          # Task 1: LSTM Autoencoder
├── task2.ipynb            # Task 2: VAE (Variational Autoencoder)
├── task3.ipynb            # Task 3: Transformer-based Music Generation
├── task4.ipynb            # Task 4: RLHF Fine-Tuning
└── result/
    ├── result_task1/      # Task 1 outputs
    │   ├── reconstruction_loss_task1.png
    │   └── generated_sample_*.mid
    ├── result_task2/      # Task 2 outputs
    │   ├── vae_training_loss.png
    │   └── vae_generated_*.mid
    ├── result_task3/      # Task 3 outputs
    │   ├── transformer_final_piece.mid
    │   └── transformer_composition_*.mid
    └── result_task4/      # Task 4 outputs
        ├── human_survey_results.csv
        └── rlhf_tuned_composition_*.mid
```

## Tasks Overview

- **Task 1**: LSTM Autoencoder for music reconstruction using MAESTRO dataset
- **Task 2**: Variational Autoencoder (VAE) for multi-style music generation
- **Task 3**: Transformer-based symbolic music generation with attention mechanism
- **Task 4**: RLHF (Reinforcement Learning from Human Feedback) fine-tuning
