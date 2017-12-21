1. 我们经常需要写脚本做一些分类，聚类，回归，预测的分析，并期望美观的图表支持。Python编写方便，有大量开源库支持。

2. 安装Python，目录不要包含空格
https://www.python.org/ftp/python/3.5.2/python-3.5.2-amd64.exe

3. 安装pip
https://bootstrap.pypa.io/get-pip.py
`python get-pip.py`


4. 配置 pip.ini，使用资源镜像
创建C:\Users\your_account\pip\pip.ini
`
[global]
index-url = http://rnd-mirrors.huawei.com/pypi/simple/

[install]
trusted-host=rnd-mirrors.huawei.com
`

5. 安装scikit
http://scikit-learn.org/stable/install.html
http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy
http://www.lfd.uci.edu/~gohlke/pythonlibs/#scipy
`
#离线安装
pip install numpy-1.13.1+mkl-cp35-cp35m-win_amd64.whl
pip install scipy-0.19.1-cp35-cp35m-win_amd64.whl

#在线安装
pip install matplotlib
pip install -U scikit-learn
`

6. 安装tensorflow
https://tensorflow.google.cn/get_started/
`
pip install tensorflow
`

7. 安装pyspark
https://spark.apache.org/docs/2.1.0/quick-start.html
http://spark.apache.org/downloads.html
建议安装 spark-1.6.3-bin-hadoop2.4 ， 兼容性较最新版本更好
`
./bin/pyspark
./bin/spark-submit
`
