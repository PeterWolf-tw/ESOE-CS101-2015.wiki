3 行 Python 解簡單的一元一次方程

剛才看到一篇《Linear equations solver in 3 lines (Python recipe)》，用3行代碼實現了解一元一次方程：
```
>>> solve("x - 2*x + 5*x - 46*(235-24) = x + 2")
3236.0
```
源碼：
```
def solve(eq,var='x'):
    eq1 = eq.replace("=","-(")+")"
    c = eval(eq1,{var:1j})
    return -c.real/c.imag
```
看上去很強大，於是就解讀下代碼吧。

首先是第一行，它將等式進行了變形，生成了一個結果為0的算式「x - 2*x + 5*x - 46*(235-24) -( x + 2)」。

第二行用eval來執行這個算式，並將x = 1j代入算式，結果是-9708+3j。

注意x = 1j，所以這個方程就化簡為「-9708+3x = 0」了，只要將-(-9708) / 3就能得到x了。

而-9708是這個複數的實部，3是這個複數的虛部，於是結果變成了「-c.real/c.imag」。

很顯然，這個函數是不能解複數方程的。

順帶一提，Python 2.x的/運算會使用整數除法，導致小數部分丟失，所以要獲得正確結果就應該使用Python 3.x。
參考

    http://www.keakon.net/2011/05/08/3%E8%A1%8CPython%E4%BB%A3%E7%A0%81%E8%A7%A3%E7%AE%80%E5%8D%95%E7%9A%84%E4%B8%80%E5%85%83%E4%B8%80%E6%AC%A1%E6%96%B9%E7%A8%8B
    http://code.activestate.com/recipes/365013-linear-equations-solver-in-3-lines/

