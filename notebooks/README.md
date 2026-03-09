# CT Kidney Classification - Notebooks

This folder contains organized Jupyter notebooks for the CT kidney image classification project.

## 📚 Notebook Organization

### Master Index
- **00_notebook_index.ipynb** - Navigation guide and project overview

### Data Workflow
1. **01_data_exploration.ipynb** - Explore and analyze the raw dataset
2. **02_data_preprocessing.ipynb** - Preprocess data with patient-level splitting
3. **03_model_training.ipynb** - Train EfficientNet-B0 model
4. **04_model_evaluation.ipynb** - Evaluate model on test set
5. **05_results_visualization.ipynb** - Create visualizations and reports

### Utility Notebooks
- **Fix_Patient_Leakage.ipynb** - Interactive guide to fix data leakage issues

## 🎯 Purpose of Each Notebook

### 00_notebook_index.ipynb
**Purpose**: Master navigation and overview
- Quick access to all notebooks
- Dependency information
- Project structure overview
- Workflow guidance

### 01_data_exploration.ipynb
**Purpose**: Exploratory Data Analysis (EDA)
- Load and inspect CT kidney images
- Analyze class distribution (Cyst, Normal, Stone, Tumor)
- Check image properties (size, format)
- Visualize sample images
- Detect patient groupings
- Generate summary statistics

### 02_data_preprocessing.ipynb
**Purpose**: Data preparation and splitting
- Extract patient IDs from filenames
- Perform patient-level train/val/test split (70/15/15)
- Copy images to organized folder structure
- Generate metadata and labels CSV files
- Verify no patient leakage between splits
- Visualize split distributions

### 03_model_training.ipynb
**Purpose**: Model training with PyTorch
- Load preprocessed dataset
- Define EfficientNet-B0 architecture
- Set up data augmentation and transforms
- Configure optimizer and learning rate scheduler
- Execute training loop with checkpointing
- Save best model based on validation accuracy
- Plot training/validation curves

### 04_model_evaluation.ipynb
**Purpose**: Comprehensive model evaluation
- Load best trained model
- Run inference on test set
- Generate confusion matrix (raw and normalized)
- Calculate per-class metrics (precision, recall, F1)
- Identify misclassified samples
- Create classification report

### 05_results_visualization.ipynb
**Purpose**: Advanced visualizations and analysis
- Comprehensive training performance plots
- Dataset distribution analysis
- Test set performance dashboard
- Class balance vs performance analysis
- Generate summary reports
- Export presentation-ready figures

### Fix_Patient_Leakage.ipynb
**Purpose**: Interactive data leakage solution
- Step-by-step patient detection
- Patient grouping analysis
- Patient-level splitting implementation
- Leakage verification checks
- Generate clean dataset

## 🔄 Recommended Workflow

1. **Start**: Run `Fix_Patient_Leakage.ipynb` if you suspect data leakage
2. **Explore**: Use `01_data_exploration.ipynb` to understand your dataset
3. **Preprocess**: Execute `02_data_preprocessing.ipynb` to prepare data
4. **Train**: Run `03_model_training.ipynb` to train the model
5. **Evaluate**: Use `04_model_evaluation.ipynb` to assess performance
6. **Visualize**: Execute `05_results_visualization.ipynb` for final reports

## 📦 Dependencies

All notebooks require the following packages:

```bash
pip install torch torchvision numpy pandas matplotlib seaborn scikit-learn pillow tqdm
```

Specific versions:
- torch >= 2.0.0
- torchvision >= 0.15.0
- numpy >= 1.24.0
- pandas >= 2.0.0
- matplotlib >= 3.7.0
- seaborn >= 0.12.0
- scikit-learn >= 1.3.0
- pillow >= 10.0.0

## 📁 Expected Directory Structure

```
project/
├── notebooks/           # All Jupyter notebooks (this folder)
├── data/
│   ├── raw/            # Original CT images
│   ├── processed_patient_split/  # Preprocessed data
│   └── metadata_patient_split/   # Labels and statistics
├── models/             # Saved model checkpoints
├── results/            # Evaluation results and plots
├── analysis/           # Analysis outputs
└── src/                # Python source code
```

## 💡 Tips

- **Always run notebooks in order** for the first time
- Use `00_notebook_index.ipynb` for quick navigation
- Each notebook is self-contained with clear section markers
- Results are automatically saved to appropriate directories
- Check the "Summary" section at the end of each notebook

## 🎓 Learning Resources

These notebooks demonstrate:
- ✅ Proper train/val/test splitting (patient-level)
- ✅ Data leakage prevention
- ✅ Deep learning with PyTorch
- ✅ Transfer learning (EfficientNet)
- ✅ Model evaluation best practices
- ✅ Scientific visualization

## 📊 Output Locations

| Notebook | Outputs |
|----------|---------|
| 01_data_exploration | Console output, sample visualizations |
| 02_data_preprocessing | `data/processed_patient_split/`, `data/metadata_patient_split/` |
| 03_model_training | `models/*.pth`, `results/efficientnet_b0_history.json` |
| 04_model_evaluation | `results/confusion_matrix.png`, `results/test_metrics.csv` |
| 05_results_visualization | `results/*.png`, `results/summary_report.txt` |

## 🐛 Troubleshooting

**Issue**: Out of memory during training
- **Solution**: Reduce `BATCH_SIZE` in notebook 03

**Issue**: CUDA not available
- **Solution**: Notebooks work on CPU too (slower)

**Issue**: Missing files
- **Solution**: Run notebooks in sequence starting from 02

## 📝 Notes

- **Patient-level splitting** is crucial to prevent data leakage
- **Random seeds** are set for reproducibility
- **Checkpoints** are saved every 5 epochs during training
- **Best model** is saved based on validation accuracy

---

**Project**: CT Kidney Classification (4 classes: Cyst, Normal, Stone, Tumor)  
**Last Updated**: February 2026
