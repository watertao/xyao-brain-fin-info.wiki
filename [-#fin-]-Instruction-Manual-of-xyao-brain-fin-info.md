**xyao-brain-fin-info** is a brain module of [wechaty-plugin-xyao](https://github.com/watertao/wechaty-plugin-xyao), it provides common features, such as showing Shanghai or Shenzhen index, the real time price of specified stock , etc...

# brain identifier
`fin`

> note：A prefix should be appended before instruction, e.g.  `fin:index`

# Supported Instructions

### _index_
`room & whisper` `everyone`

返回实时的上证或深证指数。

``` bash
# 返回上证指数
index -sh

# 返回深证指数
index -sz
```


### _dice_
`room` `everyone`

掷骰子。
返回1到6点。成绩默认保留30分钟。

``` bash
# 掷骰子
dice

# 按大小和投掷时间顺序列出群组内各掷骰者的成绩
dice -l

```

