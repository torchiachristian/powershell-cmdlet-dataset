# PowerShell Cmdlet Reference Dataset
A curated CSV dataset for developers and sysadmins.
## Download Sample
[sample.csv](sample.csv) (first 20 entries)
## Full Dataset (300+ entries)
Updated weekly. Available for purchase via Gumroad.
## Usage Example
```powershell
Import-Csv .\sample.csv | Where-Object { $_.Category -eq 'Management' }

```bash
cat > .gitignore << 'EOF'
dataset_full.csv
*.pyc
__pycache__/
