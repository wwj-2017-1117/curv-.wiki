# coding=utf-8

'''''
作者:Jairus Chan
程序:多项式曲线拟合算法
功能:最小二乘法多项式曲线拟合原理与实现
'''
import matplotlib.pyplot as plt
import numpy
import random

fig = plt.figure()
ax = fig.add_subplot(111)

# 阶数为9阶
order = 9

# 生成曲线上的各个点
x = numpy.arange(-1, 1, 0.02)
y = [((a * a - 1) * (a * a - 1) * (a * a - 1) + 0.5) * numpy.sin(a * 2) for a in x]

# 生成的曲线上的各个点偏移一下，并放入到xa,ya中去
i = 0
xa = []
ya = []
for xx in x:
    yy = y[i]
    d = float(random.randint(60, 140)) / 100
    i += 1
    xa.append(xx * d)
    ya.append(yy * d)

ax.plot(xa, ya, color='m', linestyle='', marker='.', label='original values')

# 构造矩阵A
matA = []
# 构造矩阵行数，共有(n+1)行
for i in range(0, order + 1):
    matA1 = []
    # 构造矩阵列数，共有(n+1)列
    for j in range(0, order + 1):
        tx = 0.0
        for k in range(0, len(xa)):
            dx = 1.0
            for l in range(0, j + i):
                dx = dx * xa[k]
            tx += dx
        # 第i行第j列的元素添加到向量中去
        matA1.append(tx)
    matA.append(matA1)

# 把list转换成矩阵(array)
matA = numpy.array(matA)

# 构造矩阵B
matB = []
# 构造矩阵行数，共有(n+1)行
for i in range(0, order + 1):
    ty = 0.0
    # 构造矩阵列数，只有1列
    for k in range(0, len(xa)):
        dy = 1.0
        for l in range(0, i):
            dy = dy * xa[k]
        ty += ya[k] * dy
    matB.append(ty)

# 把list转换成矩阵(array)
matB = numpy.array(matB)
# 总维度加变成(n+1)了
print("A的维度=", matA.shape, "B的维度=", matB.shape)
# 求解线性方程组，Ax = b
matAA = numpy.linalg.solve(matA, matB)

# 画出拟合后的曲线 ,print(matAA)
xxa = numpy.arange(-1, 1.06, 0.01)
yya = []
for i in range(0, len(xxa)):
    yy = 0.0
    for j in range(0, order + 1):
        dy = 1.0
        for k in range(0, j):
            dy *= xxa[i]
        dy *= matAA[j]
        yy += dy
    yya.append(yy)
ax.plot(xxa, yya, color='g', linestyle='-', marker='', label='fit values')
# 指定legend的位置右下角
plt.legend(loc=4)
plt.show()
