# Simple Animation and Pygame

The goal of this section is to animate multiple moving rigid balls that collide and bounce off one another, demonstrating the principle of conservation of momentum. While Python offers several libraries for creating animations (such as Tkinter, which we explored in the previous chapter), this section focuses on Pygame.

## Pygame Library

Pygame is a library designed specifically for writing video games. It provides wrapper modules for handling graphics, sound, and input, allowing you to develop multimedia applications quickly without writing low-level platform code. Pygame is built on top of SDL (Simple DirectMedia Layer), a cross-platform development library that provides low-level access to audio, keyboard, mouse, joystick, and graphics hardware.

Because Pygame is a third-party package, you must install it separately. We recommend pygame-ce, the community-maintained edition of Pygame: it is still actively developed (version 2.5.8 as of December 2026, with wheels up to Python 3.15), while the original pygame package has stalled at 2.6.1, with wheels only up to Python 3.13. The two are drop-in replacements—either way you write `import pygame`, and existing code runs unchanged—but precisely because the module name is the same, **never install pygame and pygame-ce into the same environment**, as they will overwrite each other. Install it with `pip`:

```bash
pip install pygame-ce numpy

```

(With uv, the equivalent is `uv add pygame-ce numpy`.) The multi-ball example later in this chapter also depends on numpy, which is installed alongside it. Once installed, you can import the module and start building interactive applications. We will walk through a simple arcade game to introduce Pygame's core concepts.

## Simple Game

In this mini-game, a ball drops from the top of the window, and the user controls a horizontal paddle at the bottom using the keyboard. If the paddle catches the ball, it bounces back up; if the ball slips past, the game ends. Here is the complete code:

```python
import pygame
import random

# Initialize pygame
pygame.init()

# Set screen dimensions
screen_width = 600
screen_height = 400
screen = pygame.display.set_mode((screen_width, screen_height))
pygame.display.set_caption("Catch the Ball")

# Color definitions
PADDLE_COLOR = (100, 200, 100)
SCREEN_COLOR = (10, 10, 10)
BALL_COLOR = (200, 30, 30)

# Game variables
ball_radius = 15
ball_speed = 180  # pixels per second
paddle_width = 100
paddle_height = 20
paddle_speed = 300  # pixels per second

# Initialize paddle position (Rect object)
paddle = pygame.Rect(screen_width // 2 - paddle_width // 2, screen_height - 40, paddle_width, paddle_height)

# Initialize ball position (Rect object, for collision detection)
ball = pygame.Rect(random.randint(0, screen_width - ball_radius * 2), 0, ball_radius * 2, ball_radius * 2)
ball_dx = random.choice([-1, 1]) * ball_speed
ball_dy = ball_speed

# Rect coordinates are integers and would truncate fractional pixels,
# so keep the exact positions as floats and sync them back into the Rects each frame
ball_pos = pygame.Vector2(ball.x, ball.y)
paddle_x = float(paddle.x)

# Game loop flag
running = True
clock = pygame.time.Clock()

# Main game loop
while running:
    # tick(60) caps the frame rate at 60 FPS and returns the milliseconds
    # since the previous frame; divided by 1000, that is dt in seconds.
    # Cap dt at 0.05s so the ball does not lurch after a hiccup.
    dt = min(clock.tick(60) / 1000, 0.05)

    # 1. Handle events
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # 2. Handle user input
    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT]:
        paddle_x -= paddle_speed * dt
    if keys[pygame.K_RIGHT]:
        paddle_x += paddle_speed * dt
    paddle_x = max(0, min(paddle_x, screen_width - paddle_width))
    paddle.x = round(paddle_x)

    # 3. Update game state
    # Move ball
    ball_pos.x += ball_dx * dt
    ball_pos.y += ball_dy * dt

    # Wall collision detection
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
    
    # Paddle collision detection
    if ball.colliderect(paddle) and ball_dy > 0:
        ball_pos.y = paddle.top - ball.height
        ball.y = round(ball_pos.y)
        ball_dy *= -1

    # Check if ball falls out of the bottom of the screen
    if ball.bottom >= screen_height:
        print("Game Over!")
        running = False

    # 4. Draw
    screen.fill(SCREEN_COLOR)  # Fill screen with black (clear screen)
    pygame.draw.ellipse(screen, BALL_COLOR, ball)  # Draw red ball
    pygame.draw.rect(screen, PADDLE_COLOR, paddle)  # Draw yellow-green paddle

    # 5. Update the screen display
    pygame.display.flip()
    
    # Frame-rate limiting already happened via clock.tick(60) at the top of the loop

# Quit game
pygame.quit()

```

The game begins by calling `pygame.init()` to initialize all imported Pygame modules, followed by `pygame.display.set_mode()` to create the game window.

We define several constants and variables (like dimensions, speeds, and colors) to track game state. A particularly important class here is `pygame.Rect`, which is used to store and manipulate rectangular areas. `Rect` objects are invaluable in game development because they simplify position tracking, layout calculations, and—most importantly—collision detection. Both the ball and the paddle are represented as `Rect` objects.

Pygame provides drawing functions to render basic shapes on a surface. Here, we use `pygame.draw.ellipse()` to render the ball and `pygame.draw.rect()` for the paddle. To ensure smooth animation and prevent flickering, Pygame employs **double buffering**. All drawing operations occur on an off-screen buffer first. When `pygame.display.flip()` is called, the entire frame is swapped onto the visible screen in a single operation.

Within the main loop, the application continuously polls keyboard input via `pygame.key.get_pressed()`, moving the paddle if the left or right arrow keys are held. Simultaneously, the program updates the ball's coordinates, reversing its horizontal or vertical speed whenever it hits a boundary or collides with the paddle (detected using the `.colliderect()` method).

Note the units of speed. `ball_speed = 180` means 180 pixels per second, not per frame; the distance moved each frame is `speed * dt`, where dt is the number of seconds since the previous frame, converted from the milliseconds returned by `clock.tick(60)`. The payoff: if the machine drops frames, dt grows and the ball simply travels farther that frame, so its overall speed stays the same. Had the speed been hard-coded as "3 pixels per frame", the whole game would slow down whenever the frame rate dipped. `clock.tick(60)` also caps the frame rate at 60 FPS so the loop does not spin uselessly and eat a whole CPU core.

## Generating Random Numbers

While most general-purpose programs require deterministic results, games rely heavily on randomness to create variety and unpredictable challenges. In Pygame and standard Python development, this is handled by the built-in `random` module.

The `random` module provides several utility functions for generating random values:

* `random.random()`: Returns a random floating-point number between 0 and 1, including 0 but not 1.
* `random.uniform(a, b)`: Returns a random floating-point number between a and b. It is implemented as `a + (b-a) * random()`, and because of floating-point rounding the endpoint b may or may not be included—whether the range is [a, b) or [a, b] depends on rounding, so do not rely on b being excluded.
* `random.randint(a, b)`: Returns a random integer within a specified range defined by parameters a and b, inclusive of both endpoints.
* `random.choice(sequence)`: Returns a random element from a non-empty sequence.
* `random.shuffle(sequence)`: Randomly shuffles the positions of elements in a sequence.
* `random.sample(population, k)`: Selects k unique random elements from a population sequence. Note that the population must be a sequence (a list, tuple, string, `range`, ...); since Python 3.11 a `set` is no longer accepted and raises an error, so convert first, e.g. `random.sample(sorted(s), k)`.

```python
import random

# Define a list
my_list = ['apple', 'banana', 'cherry', 'date', 'elderberry', 'fig', 'grape']

# Shuffle the list using random.shuffle
random.shuffle(my_list)

# Print the shuffled list
print("Shuffled list:", my_list)

# Use random.sample to randomly select 3 items
selected_items = random.sample(my_list, 3)

# Print the selected items
print("Selected items:", selected_items)

```

Running the program above will show different results each time.

## Multiple Balls in Motion

Now let's tackle the momentum conservation simulation: rendering and moving multiple balls that collide with one another. To model this, we define a custom `Ball` class to encapsulate each ball's physical state (position, velocity, color, and size).

Modeling realistic elastic collisions requires vector math. When two balls collide, we decompose their velocity vectors into two components: one component parallel to the normal line (the line connecting the centers of the two spheres) and one component perpendicular to it (tangent to the collision). Under the conservation of momentum (assuming equal mass), the normal velocity components swap, while the tangential velocity components remain unaffected. We calculate the new velocities and convert them back into standard x and y coordinates for the next animation frame.

The program is as follows:

```python
import pygame
import sys
import math
import numpy as np
import random

# Initialize Pygame
pygame.init()

# Set display screen size
SCREEN_WIDTH, SCREEN_HEIGHT = 450, 450
screen = pygame.display.set_mode((SCREEN_WIDTH, SCREEN_HEIGHT))
pygame.display.set_caption("Bouncing Balls")  # Window title

# Define Ball class
class Ball:
    def __init__(self, screen, position, speed):
        self.screen = screen  # Drawing surface
        self.position = np.array(position, dtype=float)  # Position (x, y)
        self.speed = np.array(speed, dtype=float)        # Velocity (vx, vy)
        self.radius = 30  # Ball radius
        # Ball color, randomly generated
        self.color = (random.randint(0, 255), random.randint(0, 255), random.randint(0, 255))

    # Check if ball hits boundary
    def hit_boundary_check(self):
        # If ball hits left or right boundary
        if self.position[0] + self.radius >= SCREEN_WIDTH:
            self.position[0] = SCREEN_WIDTH - self.radius
            self.speed[0] = -abs(self.speed[0])
        elif self.position[0] - self.radius <= 0:
            self.position[0] = self.radius
            self.speed[0] = abs(self.speed[0])
            
        # If ball hits top or bottom boundary
        if self.position[1] + self.radius >= SCREEN_HEIGHT:
            self.position[1] = SCREEN_HEIGHT - self.radius
            self.speed[1] = -abs(self.speed[1])
        elif self.position[1] - self.radius <= 0:
            self.position[1] = self.radius
            self.speed[1] = abs(self.speed[1])

    # Update ball position; dt is seconds since the last frame, speed is pixels/second
    def update(self, dt):
        self.hit_boundary_check()  # Check if ball hits boundary
        self.position += self.speed * dt # Move

    # Draw ball to screen
    def draw(self):
        pygame.draw.circle(screen, self.color, self.position.astype(int), self.radius)  # Draw ball on screen


# Collision detection and handling function
def hit_others_check(a, b):
    # Calculate distance between ball centers
    dist_vec = a.position - b.position
    dist = np.linalg.norm(dist_vec)

    # If the centers are at least a radii-sum apart, the balls do not overlap
    if dist >= a.radius + b.radius:
        return

    if dist == 0:
        # Centers coincide exactly, so the connecting line is undefined;
        # pick an arbitrary direction to push them apart along
        normal = np.array([1.0, 0.0])
    else:
        # Collision normal direction (line connecting centers)
        normal = dist_vec / dist

    # Positional correction: push each ball back by half the overlap along
    # the connecting line, leaving them exactly touching. Changing only the
    # velocities would leave them still overlapping next frame, retriggering
    # the collision over and over and making them stick and jitter.
    overlap = a.radius + b.radius - dist
    a.position += normal * (overlap / 2)
    b.position -= normal * (overlap / 2)

    # Projection of the relative velocity onto the normal
    relative_velocity = a.speed - b.speed
    velocity_along_normal = np.dot(relative_velocity, normal)

    # If the balls are already moving apart, the positional correction above
    # is enough; do not swap velocities again
    if velocity_along_normal > 0:
        return

    # Simple conservation of momentum (assuming equal mass):
    # swap the velocity components along the normal
    a.speed -= velocity_along_normal * normal
    b.speed += velocity_along_normal * normal

balls = []  # Create 9 ball instances with initial positions and velocities (pixels/second)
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

# Main game loop
while True:
    # Seconds since the last frame, capped at 60 FPS; dt is clamped to 0.05s
    # so the balls do not lurch after a hiccup
    dt = min(clock.tick(60) / 1000, 0.05)

    for event in pygame.event.get():
        # Exit the game if the close window button is clicked
        if event.type == pygame.QUIT:
            pygame.quit()
            sys.exit()

    # 1. Physics calculation
    # Check collisions between balls and update velocities
    for i in range(number_balls):
        for j in range(i + 1, number_balls):
            hit_others_check(balls[i], balls[j])

    # Update all ball positions
    for i in range(number_balls):
        balls[i].update(dt)

    # 2. Draw
    # Fill the entire screen background with white
    screen.fill((225, 225, 225))

    # Draw all balls
    for i in range(number_balls):
        balls[i].draw()

    # 3. Refresh screen display
    pygame.display.flip()

    # Frame-rate limiting already happened via clock.tick(60) at the top of the loop

```

As in the catching game, speeds here are in pixels per second and `update(dt)` advances each ball by `position += speed * dt`, so the balls move at the same rate regardless of frame rate. Collision handling also does one thing beyond swapping velocity components: a positional correction that pushes overlapping balls apart along the line of centers, each by half the overlap. Without it, the balls would still be overlapping after their velocities change, get flagged as colliding again on the next frame, and tend to stick, jitter, or pass through each other.

The program output looks roughly like this:

![](images/013.gif)
