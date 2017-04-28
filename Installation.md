```
cd XlinkAnalyzerX
make
make app-install
```
The above fails on my old Mac, for the moment what I do is:
* Set Makefile to use external python 3.6
* Run:
```
make
make app-install
/Users/kosinski/anaconda/envs/imp2.7.0/bin/python -m pip install --upgrade --no-deps dist/ChimeraX_XlinkAnalyzerX-0.1-py3-none-any.whl 

cp -r /Users/kosinski/anaconda/envs/imp2.7.0/lib/python3.6/site-packages/ChimeraX_XlinkAnalyzerX-0.1.dist-info /Applications/ChimeraX.app/Contents/lib/python3.6/site-packages/
cp -r /Users/kosinski/anaconda/envs/imp2.7.0/lib/python3.6/site-packages/chimerax/xlinkanalyzer /Applications/ChimeraX.app/Contents/lib/python3.6/site-packages/chimerax/
```

