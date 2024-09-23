#Lehre #Ressourcen 

**Same Info in Document Format:** [bwUniCluster2.0](https://unimannheimde.sharepoint.com/:w:/r/sites/InterneProzesse118/_layouts/15/Doc.aspx?sourcedoc=%7B2AB555D9-A8F3-4C5E-BF43-E3430EB8CF09%7D&file=BWUniCluster2.docx&action=default&mobileredirect=true)
### Getting Started
1) Register: https://wiki.bwhpc.de/e/Registration/bwUniCluster
2) Setup 2FA (if not already done): https://wiki.bwhpc.de/e/Registration/2FA -> Microsoft Authenticator works fine
3) Login:

```
ssh ma_<username>@bwunicluster.scc.kit.edu
OTP: <OTP>
Password: <your_password>
```

4) Upload repo:

```
scp -r path/to/your/local/dir ma_<username>@bwunicluster.scc.kit.edu:/path/to/your/remote/dir
```

5) Read into the different node ("queue" specs): https://wiki.bwhpc.de/e/BwUniCluster2.0/Batch_Queues#sbatch_-p_queue
6) Create virtual env using conda & install your packages:

```
module load devel/miniconda/3 
source $MINICONDA_HOME/etc/profile.d/conda.sh 
conda create -n myenv
```

7) Create a script (for parameters see: [Slurm](https://wiki.bwhpc.de/e/BwUniCluster2.0/Slurm)):

```
#!/bin/bash 
#SBATCH --error=error.txt 
#SBATCH --partition=dev_gpu_4 
#SBATCH --gres=gpu:1 
#SBATCH --cpus-per-task=1 
#SBATCH --time=5:00  

module load devel/miniconda/3 
module load devel/python/3.8.6_gnu_10.2 

conda activate my env  
python -c "import torch, os;\     print('Device count ', torch.cuda.device_count());\     print('Is cuda available? ',torch.cuda.is_available());\     print(vars(os.environ));\     print(torch.zeros((1,1)).cuda());"
```

8) Schedule script and get info:

```
sbatch yourscript.sh
squeue
```

### Experiences
support responds quickly