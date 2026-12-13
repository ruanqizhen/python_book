# 简单动画和 Pygame

这一节的目标是在屏幕上绘制多个可以移动的刚性小球，它们之间会碰撞反弹。用于演示初中物理中讲解的动量守恒原理。Python 中有很多库都可以用来实现动画，比如上文介绍的 Tkinter。这一节着重介绍一下 Pygame 库。

## Pygame 库

Pygame 顾名思义，是专为电子游戏设计的。它提供了创建游戏所需的图形和声音库。它允许用户快速地开发游戏，而不需要从头开始编写底层的代码。Pygame 基于 SDL（Simple DirectMedia Layer），这是一种跨平台的多媒体库，用于处理视频、声音、输入设备等。

Pygame 不是 Python 自带的，需要额外安装。这里推荐安装 pygame-ce：它是原版 pygame 的社区维护版（Community Edition），目前仍在活跃更新（截至 2026 年 12 月为 2.5.8，提供至 Python 3.15 的 wheel），而原版 pygame 停留在 2.6.1，wheel 只到 Python 3.13。两者用法完全相同，装好后都是 `import pygame`，现有代码无需改动；但正因为模块名相同，**不要把 pygame 和 pygame-ce 同时装进同一个环境**，它们会互相覆盖。用 Python 的包管理器 pip 安装：

```bash
pip install pygame-ce numpy

```

（用 uv 管理项目的话，则是 `uv add pygame-ce numpy`。）多球碰撞示例还依赖 numpy 库，已一并安装。

一旦安装好了，就可以导入 pygame 模块并开始编写游戏代码了。我们使用一个简易的小游戏来介绍一下如何使用 pygame。

## 简单游戏

假设，我们要编写一个简单的小游戏：屏幕上，有一个小球随机落下，频幕下方，用户可以控制一个水平移动的木板。如果木板接住小球，小球就会弹起，否则小球落下，游戏结束。下面是这个游戏的程序：

```python
import pygame
import random

# 初始化 pygame
pygame.init()

# 设置屏幕尺寸
screen_width = 600
screen_height = 400
screen = pygame.display.set_mode((screen_width, screen_height))
pygame.display.set_caption("接球小游戏")

# 颜色定义
PADDLE_COLOR = (100, 200, 100)
SCREEN_COLOR = (10, 10, 10)
BALL_COLOR = (200, 30, 30)

# 游戏变量
ball_radius = 15
ball_speed = 180  # 像素/秒
paddle_width = 100
paddle_height = 20
paddle_speed = 300  # 像素/秒

# 初始化木板位置 (Rect 对象)
paddle = pygame.Rect(screen_width // 2 - paddle_width // 2, screen_height - 40, paddle_width, paddle_height)

# 初始化球的位置 (Rect 对象，用于碰撞检测)
ball = pygame.Rect(random.randint(0, screen_width - ball_radius * 2), 0, ball_radius * 2, ball_radius * 2)
ball_dx = random.choice([-1, 1]) * ball_speed
ball_dy = ball_speed

# Rect 的坐标是整数，分数像素会被截断，所以另用浮点数保存精确位置，每帧再同步回 Rect
ball_pos = pygame.Vector2(ball.x, ball.y)
paddle_x = float(paddle.x)

# 游戏循环标志
running = True
clock = pygame.time.Clock()

# 游戏主循环
while running:
    # tick(60) 把帧率限制在 60 FPS 以内，并返回距上一帧的毫秒数；换算成秒就是 dt
    # dt 最多按 0.05 秒算，避免窗口卡顿后小球一下子跳太远
    dt = min(clock.tick(60) / 1000, 0.05)

    # 1. 处理事件
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # 2. 处理用户输入
    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT]:
        paddle_x -= paddle_speed * dt
    if keys[pygame.K_RIGHT]:
        paddle_x += paddle_speed * dt
    paddle_x = max(0, min(paddle_x, screen_width - paddle_width))
    paddle.x = round(paddle_x)

    # 3. 更新游戏状态
    # 移动球
    ball_pos.x += ball_dx * dt
    ball_pos.y += ball_dy * dt

    # 墙壁碰撞检测
    if ball_pos.x <= 0:
        ball_pos.x = 0
        ball_dx = abs(ball_dx)
    elif ball_pos.x >= screen_width - ball.width:
        ball_pos.x = screen_width - ball.width
        ball_dx = -abs(ball_dx)
    if ball_pos.y <= 0:
        ball_pos.y = 0
        ball_dy = abs(ball_dy)
    ball.x = round(ball_pos.x)
    ball.y = round(ball_pos.y)
    
    # 木板碰撞检测
    if ball.colliderect(paddle) and ball_dy > 0:
        ball_pos.y = paddle.top - ball.height
        ball.y = round(ball_pos.y)
        ball_dy *= -1

    # 检查球是否掉出屏幕底部
    if ball.bottom >= screen_height:
        print("游戏结束！")
        running = False

    # 4. 绘制
    screen.fill(SCREEN_COLOR)  # 使用黑色填充屏幕 (清屏)
    pygame.draw.ellipse(screen, BALL_COLOR, ball)  # 绘制红色的球
    pygame.draw.rect(screen, PADDLE_COLOR, paddle)  # 绘制黄绿色的木板

    # 5. 更新屏幕显示
    pygame.display.flip()
    
    # 帧率限制已在循环开头用 clock.tick(60) 完成

# 退出游戏
pygame.quit()

```

在上面的程序中，导入 pygame 模块后，先要调用 `init()` 方法对其初始化。然后使用 `display.set_mode()` 方法，设置游戏窗口的尺寸。

程序设定了一些游戏中的常数和变量，比如球的颜色，运动速度等。其中 `pygame.Rect` 是一个类，它用来存储和操作矩形区域的坐标和尺寸。这个类在游戏开发中非常有用，因为它提供了一种简便的方式来跟踪游戏元素（如角色、障碍物、按钮等）的位置和大小，并且可以轻松地用来检测碰撞和进行界面布局。我们为游戏中的两个物体，球和木板都定义为了 `Rect` 的对象。

pygame 提供了绘制简单形状的函数，比如绘制圆球，可以使用 `draw.ellipse()` 方法；绘制矩形木板，可以使用 `draw.rect()` 方法。pygame 在绘制图形时，并不会直接绘制到屏幕上，因为这样会影响动画效果。它首先把所有需要绘制的图形都绘制在**缓冲区**里，当调用 `display.flip()` 方法时，再把已经绘制好的图案显示到屏幕上，这样就不容易出现闪烁、残影等问题了。

在程序运行的主循环中，一直在检测用户是否有按下左右箭头按键，如果有，则会相应改变木板的位置。同时，程序也在一直监视小球的位置，如果小球与墙壁或木板发生碰撞，则改变它的速度，让它反弹。

注意速度的单位。上面 `ball_speed = 180` 表示每秒移动 180 像素，而不是每帧移动多少像素；每帧实际移动的距离是 `速度 * dt`，其中 dt 是距上一帧的秒数，由 `clock.tick(60)` 返回的毫秒数换算而来。这样写的好处是：机器掉帧时 dt 变大，小球单帧就多走一点，总速度不变；如果把速度写死成“每帧 3 像素”，帧率一降，整个游戏就会跟着变慢。`clock.tick(60)` 同时还把帧率上限压在 60 FPS，避免循环空转占满 CPU。

## 生成随机数

多数程序不需要有随机因素，它们需要的是准确的结果。但是随机对于游戏却非常重要。用户不会喜欢每次打开游戏，看到的过程都是一模一样的，他们需要一些不可预期的新奇感。这时候，随机数就派上用场了。

在 Python 中生成随机数的主要方式是通过内置的 `random` 模块，这个模块提供了多种生成随机数的函数。下面是一些最常用的功能：

* `random.random()`: 返回一个 0 到 1 之间的随机浮点数，其中包括 0 但不包括 1。
* `random.uniform(a, b)`: 返回 a、b 之间的随机浮点数。它的实现是 `a + (b-a) * random()`，受浮点舍入影响，端点 b 有可能取到、也可能取不到，所以严格说范围是 [a, b) 还是 [a, b] 取决于舍入，不要依赖“一定取不到 b”。
* `random.randint(a, b)`: 返回一个指定范围内的随机整数，范围由参数 a 和 b 定义，包括两端的边界值。
* `random.choice(sequence)`: 从一个非空序列中返回一个随机元素。
* `random.shuffle(sequence)`: 将序列随机打乱位置。
* `random.sample(population, k)`: 从总体序列中选择 k 个唯一的随机元素。注意 population 必须是序列（如列表、元组、字符串、`range`）；Python 3.11 起不再接受集合，传 `set` 会直接报错，想从集合里抽样先转成序列，例如 `random.sample(sorted(s), k)`。

```python
import random

# 定义一个列表
my_list = ['apple', 'banana', 'cherry', 'date', 'elderberry', 'fig', 'grape']

# 使用random.shuffle打乱列表
random.shuffle(my_list)

# 打印打乱后的列表
print("Shuffled list:", my_list)

# 使用 random.sample 随机选择 3 个元素
selected_items = random.sample(my_list, 3)

# 打印选择的元素
print("Selected items:", selected_items)

```

运行上面的程序，每次都会看到不一样的结果。

## 多个球运动

回到本节最初的那个问题：“绘制多个可以移动的刚性小球，它们之间会碰撞反弹。”由于有多个球，我们可以定义一个球的类，包含所有球的属性和方法，然后让每个球都是一个实例。

另一个麻烦的地方是，两球碰撞后的速度如何改变。它们的速度大小方向，碰撞位置都可能不同。如果只采用简单规则，像上面示例那样，球的运动看起来就会特别不真实。所以，在程序里，我们定义了一些向量运算，它们的目的是当两球相撞时，把两个球的速度都分解为两个向量，一个是沿着两球连线方向的运动分量，另一个是垂直于两球连线方向的运动分量。假设所有球的质量相同，那么按照动量守恒定理，两个球沿着连线方向上的运动分量应该互换，而垂直于连线方向上的运动分量保持不变。在做完上述计算后，在把每个球的两部分运动分量转换成沿着 x 和 y 坐标轴上的分量，就可以继续了。

这个程序如下：

```python
import pygame
import sys
import math
import numpy as np
import random

# 初始化 Pygame
pygame.init()

# 设置显示屏幕的大小
SCREEN_WIDTH, SCREEN_HEIGHT = 450, 450
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption("弹跳小球")  # 窗口标题

# 定义球类
class Ball:
    def __init__(self, screen, position, speed):
        self.screen = screen  # 绘图表面
        self.position = np.array(position, dtype=float)  # 位置 (x, y)
        self.speed = np.array(speed, dtype=float)        # 速度 (vx, vy)
        self.radius = 30  # 球的半径
        # 球的颜色，随机生成
        self.color = (random.randint(0, 255), random.randint(0, 255), random.randint(0, 255))

    # 检查球是否撞到边界
    def hit_boundary_check(self):
        # 如果球撞到左右边界
        if self.position[0] + self.radius >= SCREEN_WIDTH:
            self.position[0] = SCREEN_WIDTH - self.radius
            self.speed[0] = -abs(self.speed[0])
        elif self.position[0] - self.radius <= 0:
            self.position[0] = self.radius
            self.speed[0] = abs(self.speed[0])
            
        # 如果球撞到上下边界
        if self.position[1] + self.radius >= SCREEN_HEIGHT:
            self.position[1] = SCREEN_HEIGHT - self.radius
            self.speed[1] = -abs(self.speed[1])
        elif self.position[1] - self.radius <= 0:
            self.position[1] = self.radius
            self.speed[1] = abs(self.speed[1])

    # 更新球的位置，dt 是距上一帧的秒数，速度单位是像素/秒
    def update(self, dt):
        self.hit_boundary_check()  # 检查球是否撞到边界
        self.position += self.speed * dt # 移动

    # 绘制球到屏幕上
    def draw(self):
        pygame.draw.circle(self.screen, self.color, tuple(self.position.astype(int)), self.radius)  # 在屏幕上绘制球


# 碰撞检测与处理函数
def hit_others_check(a, b):
    # 计算两球中心的距离
    dist_vec = a.position - b.position
    dist = np.linalg.norm(dist_vec)

    # 如果两个球之间的距离不小于它们半径之和，说明没有重叠，不用处理
    if dist >= a.radius + b.radius:
        return

    if dist == 0:
        # 两球中心完全重合时连线方向无从定义，随意选一个方向把它们推开
        normal = np.array([1.0, 0.0])
    else:
        # 碰撞法线方向（连心线方向）
        normal = dist_vec / dist

    # 位置修正：沿连线把重叠的部分各推开一半，让两球刚好相切。
    # 只改速度不分离重叠的话，下一帧它们还叠在一起，会反复触发碰撞、粘连抖动。
    overlap = a.radius + b.radius - dist
    a.position += normal * (overlap / 2)
    b.position -= normal * (overlap / 2)

    # 计算相对速度在法线方向上的投影
    relative_velocity = a.speed - b.speed
    velocity_along_normal = np.dot(relative_velocity, normal)

    # 如果两球已经在分离，只做上面的位置修正，不再交换速度
    if velocity_along_normal > 0:
        return

    # 简单的动量守恒（假设质量相等）：交换法线方向的速度分量
    a.speed -= velocity_along_normal * normal
    b.speed += velocity_along_normal * normal

balls = []  # 创建9个球的实例并设置初始位置和速度（速度单位：像素/秒）
balls.append(Ball(screen, [100, 100], [90, 0]))
balls.append(Ball(screen, [100, 200], [-60, -60]))
balls.append(Ball(screen, [100, 300], [0, 90]))
balls.append(Ball(screen, [200, 100], [-30, -60]))
balls.append(Ball(screen, [200, 200], [-60, -30]))
balls.append(Ball(screen, [200, 300], [0, 90]))
balls.append(Ball(screen, [300, 100], [30, 60]))
balls.append(Ball(screen, [300, 200], [120, 120]))
balls.append(Ball(screen, [300, 300], [60, 30]))

number_balls = len(balls)
clock = pygame.time.Clock()

# 主游戏循环
while True:
    # 距上一帧的秒数，帧率上限 60 FPS；dt 最多按 0.05 秒算，避免卡顿后小球跳太远
    dt = min(clock.tick(60) / 1000, 0.05)

    for event in pygame.event.get():
        # 如果点击关闭窗口则退出游戏
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()

    # 1. 物理计算
    # 检查球之间的碰撞并更新速度
    for i in range(number_balls):
        for j in range(i + 1, number_balls):
            hit_others_check(balls[i], balls[j])

    # 更新所有球的位置
    for i in range(number_balls):
        balls[i].update(dt)

    # 2. 绘制
    # 用白色填充整个屏幕背景
    screen.fill((225, 225, 225))

    # 绘制所有的球
    for i in range(number_balls):
        balls[i].draw()

    # 3. 刷新屏幕显示
    pygame.display.flip()

    # 帧率限制已在循环开头用 clock.tick(60) 完成

```

和接球游戏一样，这里速度的单位也是像素/秒，`update(dt)` 里用 `位置 += 速度 * dt` 推进，帧率变化不会影响球速。碰撞处理除了交换速度分量，还多了一步位置修正：两球重叠时沿连心线把它们各推开重叠量的一半。少了这一步，两球改完速度后仍叠在一起，下一帧又被判定为碰撞，容易粘连、抖动，甚至互相穿过去。

程序运行结果大致如下：

![](images/013.gif)
