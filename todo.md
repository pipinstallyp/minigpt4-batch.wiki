Going to make setup.py for windows. 

git clone https://github.com/Keith-Hon/bitsandbytes-windows.git
cd bitsandbytes-windows
pip3 install -e .

This is bitsandbytes windows. 


wget https://huggingface.co/ckpt/minigpt4-7B/resolve/main/prerained_minigpt4_7b.pth -O ./checkpoint.pth
wget https://huggingface.co/ckpt/minigpt4/resolve/main/blip2_pretrained_flant5xxl.pth -O ./blip2_pretrained_flant5xxl.pth

pip install cmake
pip install lit
pip install -q salesforce-lavis
pip install -q accelerate
pip install -q git+https://github.com/huggingface/transformers.git -U


```
PyTorch Version:  2.0.1
Torchvision Version:  0.15.2
```

Create venv script from: https://github.com/bmaltais/kohya_ss/blob/master/setup.bat

Then test it on my windows machine. Make it work, and keep doing changes in the repo till it does.