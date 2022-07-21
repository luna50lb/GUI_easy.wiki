
# Hello World (機械学習 ver.)
## データのロードと呼び出し
- ロード
```
from sklearn.datasets import fetch_openml
mnist=fetch_openml('mnist_784', version=1)
X,y=mnist['data'], mnist['target']
```
- 呼び出しの例
```
for jv in np.arange(0, 5):
    plt.imshow(X.to_numpy()[jv].reshape(28,28))
    plt.show()
    plt.close('all')
```