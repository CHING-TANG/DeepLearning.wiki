* [基本名詞](#基本名詞)
* [Tensorflow簡易流程](#Tensorflow簡易流程)
* [tf函數](#tf函數)
  * [constant](#constant)
  * [Variable](#variable)
  * [assign](#assign)
  * [placeholder](#placeholder)
  * [Session](#session)
  * [zeros](#zeros)


# 基本名詞 #

```
#!text

graph : 表示一整個計算任務(建立運算元)
op. : graph 中的節點，也就是對資料的操作
Session : 在 Session 中才會執行 graph
tensor : 表示數據資料，a multidimensional array of numbers
variable : 表示變數資料，負責維護狀態
feed：資料輸入
fetch : 資料輸出
```
# Tensorflow簡易流程 #

```
#!text

製作 Graph：宣告 op. 表示資料操作（常數、運算子等等）
宣告 Variable：用變數儲存狀態
初始化 Variable
開啟 Session 執行 Graph
```
# **tf函數** #

## [constant](https://www.tensorflow.org/api_docs/python/tf/constant) ##
```
#!text
呼叫 tf.constant 時就進行初始化
constant(
    value,
    dtype=None,
    shape=None,
    name='Const',
    verify_shape=False
)
```

```
#!text

value: A constant value (or list) of output type dtype.
dtype: The type of the elements of the resulting tensor.
shape: Optional dimensions of resulting tensor.
name: Optional name for the tensor.
verify_shape: Boolean that enables verification of a shape of values.
```

## [Variable](https://www.tensorflow.org/api_docs/python/tf/Variable) ##
```
#!text
tf.Variable 時並不會進行初始化
Constant一般是常量，可以被賦值給Variables，constant儲存在graph中，
如果graph重複載入那麼constant也會重複載入，其非常浪費資源，如非必要儘量不使用其儲存大量資料。
而Variables在每個session中都是單獨儲存的，甚至可以單獨存在一個參數伺服器上。
搭配 variable_new = tf.assign(variable_old, [value])
```
```
#!python
W = tf.Variable([.3], dtype=tf.float32)   
b = tf.Variable([-.3], dtype=tf.float32)
x = tf.placeholder(tf.float32)
linear_model = W * x + b
init = tf.global_variables_initializer()   #初始化 variable 
sess.run(init)      #初始化 variable 
print(sess.run(linear_model, {x:[1,2,3,4]}))
->[ 0.    0.30000001  0.60000002  0.90000004]
y = tf.placeholder(tf.float32)  
squared_deltas = tf.square(linear_model - y)    #計算每個誤差的平方
loss = tf.reduce_sum(squared_deltas)      #把平方後的誤差加總
print(sess.run(loss, {x:[1,2,3,4], y:[0,-1,-2,-3]}))
->23.66
fixW = tf.assign(W, [-1.])  #調整variables的值
fixb = tf.assign(b, [1.])   #調整variables的值
sess.run([fixW, fixb])
print(sess.run(loss, {x:[1,2,3,4], y:[0,-1,-2,-3]}))
->0.0
```
## [assign]() ##
```
#!text

variable_new = tf.assign(variable_old, [value])

```

## [placeholder]() ##
```
placeholder 是一種可以讓 computational graph 保留輸入欄位的節點，其允許實際的輸入值留到後來再指定。
a = tf.placeholder(tf.float32)
b = tf.placeholder(tf.float32)
adder_node = a + b  # 加號（+）等同於 tf.add(a, b) 的效果
print(sess.run(adder_node, {a: 3, b:4.5}))
7.5
print(sess.run(adder_node, {a: [1,3], b: [2, 4]}))
[ 3.  7.]
```


## Session ##

執行運算
```
方法一
sess = tf.Session()    #開啟Session,GPU已在吃記憶體
print(sess.run(formual))
sess.close()    #關閉Session

方法二
with tf.Session() as sess:
    print(sess.run(formual))

```

## [zeros](https://www.tensorflow.org/api_docs/python/tf/zeros) ##
```
tf.zeros([3, 4], tf.int32) ==> [[0, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0]]
```