# matlab方括号内空格不当，导致约束表达式被错误拆分为两组约束
## 背景
我设置了一个约束，文字较长：
Constraints = [Constraints, Cg*vars.P_g - vars.P_l -P_crank == A_p * vars.P_Branch];

结果原本有可行解的问题，一下子不可行了，我只是增加了P_crank，电力系统中表现为负荷多了一些，改动P_crank=0就可以回到原问题，但依旧无可行解
## 解决经过

让gpt帮我检查了一下这个数学问题建模到底存在什么问题，发现gpt调用了gurobi的iis功能，于是搜索发现iis可以检查具体是什么约束导致问题不可行。

初步尝试后，发现是某一个节点在最后一个时间步的负荷量无可行解，也即Cg*vars.P_g - vars.P_l -P_crank == A_p * vars.P_Branch中的P_l既要大于PL_low，又要小于0，后者是我并没有建立的约束，于是继续追问gpt，结果是因为matlab将方括号[]中的式子拆成了两部分。。类似于matlab的矩阵表达。。无语

gpt给出的分析如下：
## 问题分析

这是 MATLAB 方括号 `[]` 的语法歧义，不是 Gurobi 的问题。

在方括号中，空格既可能表示横向拼接，也可能属于数学运算：

```matlab
[5 -2]      % 结果为 [5, -2]
[5 - 2]     % 结果为 3
```

原约束：

```matlab
Constraints = [Constraints, ...
    Cg*vars.P_g - vars.P_l -P_crank == A_p*vars.P_Branch];
```

由于 `-P_crank` 前后缺少空格，MATLAB 将其错误解析成多个拼接项。YALMIP 允许约束对象拼接，因此不会立即报语法错误，而是生成错误的数学模型。

建议采用无歧义写法：

```matlab
powerBalance = Cg*vars.P_g ...
    - vars.P_l ...
    - P_crank ...
    - A_p*vars.P_Branch;

Constraints = [Constraints, powerBalance == 0];
```

建议：

- 二元运算符两侧始终保留空格，例如 `A - B`。
- 较长约束先定义表达式，再加入 `Constraints`。
- IIS 只在模型被判定为不可行时运行。

