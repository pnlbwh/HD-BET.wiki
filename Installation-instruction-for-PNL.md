```
conda create -y -n hd-bet python=3.6
git clone git@github.com:pnlbwh/HD-BET.git
cd HD-BET/
pip install .
conda install pytorch torchvision pytorch-cuda=12.1 -c pytorch -c nvidia
```

The last `pytorch-cuda=12.1` makes it possible to run `hd-bet` on our GPUs that are CUDA `v12.*` compatible. Both channels `-c pytorch -c nvidia` are necessary to install dependencies of `pytorch-cuda=12.1`


