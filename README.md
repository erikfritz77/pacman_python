# pacman_python
a basic pacman game running in python that i put together with co pilot
# Pac-Man (Python + Pygame)

A simple Pac-Man clone built with **Python** and **Pygame**.  
Navigate the maze, eat dots and power pellets, and avoid the ghost… unless you’re powered up!

---

## 🎮 Features
- Classic Pac-Man maze layout
- Collectible dots and power pellets
- Ghost that chases Pac-Man
- Power-up mode where Pac-Man can defeat the ghost
- Warp tunnels for quick escapes
- Game Over screen when caught

---

## 🛠 Requirements
- Python 3.8+
- [Pygame](https://www.pygame.org/news) library

Install dependencies:
```bash
pip install pygame

# code below
import pygame
import sys
import random

# Initialize pygame
pygame.init()

# Constants
TILE_SIZE = 30
FPS = 10

# Maze layout
maze = [
    [2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2],
    [2,3,1,1,1,2,1,1,1,1,1,1,1,2,1,1,1,1,3,2],
    [2,1,2,2,1,2,1,2,2,2,2,2,1,2,1,2,2,1,1,2],
    [2,1,2,2,1,1,1,1,2,2,2,1,1,1,1,2,2,1,1,2],
    [2,1,1,1,1,2,2,1,1,2,1,1,2,2,1,1,1,1,1,2],
    [2,1,2,2,1,2,2,2,1,2,1,2,2,2,1,2,2,1,1,2],
    [2,1,2,2,1,1,1,1,1,1,1,1,1,1,1,2,2,1,1,2],
    [2,1,1,1,1,2,2,2,2,0,2,2,2,2,1,1,1,1,1,2],
    [2,2,2,2,1,2,0,0,0,0,0,0,0,2,1,2,2,2,2,2],
    [0,0,0,2,1,2,0,2,2,0,2,2,0,2,1,2,0,0,0,0],
    [2,2,2,2,1,2,0,0,0,0,0,0,0,2,1,2,2,2,2,2],
    [2,1,1,1,1,2,2,2,2,2,2,2,2,2,1,1,1,1,1,2],
    [2,1,2,2,1,1,1,1,1,1,1,1,1,1,1,2,2,1,1,2],
    [2,1,2,2,1,2,2,2,1,2,1,2,2,2,1,2,2,1,1,2],
    [2,1,1,1,1,2,2,1,1,2,1,1,2,2,1,1,1,1,1,2],
    [2,1,2,2,1,2,2,1,2,2,2,1,2,2,1,2,2,1,1,2],
    [2,1,2,2,1,1,1,1,2,2,2,1,1,1,1,2,2,1,1,2],
    [2,3,1,1,1,2,1,1,1,1,1,1,1,2,1,1,1,1,3,2],
    [2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2]
]

ROWS, COLS = len(maze), len(maze[0])
WIDTH, HEIGHT = COLS * TILE_SIZE, ROWS * TILE_SIZE

# Colors
BLACK = (0, 0, 0)
YELLOW = (255, 255, 0)
WHITE = (255, 255, 255)
RED = (255, 0, 0)
BLUE = (0, 0, 255)
PURPLE = (128, 0, 128)

# Setup screen
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Pac-Man")

# Pac-Man and Ghost positions
pacman_x, pacman_y = 1, 1
ghost_x, ghost_y = 18, 5
ghost_home_x, ghost_home_y = 9, 9

# Power-up state
power_up_active = False
power_up_timer = 0
POWER_UP_DURATION = FPS * 5

# Font
font = pygame.font.SysFont(None, 48)

def draw_text(text, color, x, y):
    img = font.render(text, True, color)
    screen.blit(img, (x, y))

def can_move(x, y):
    return 0 <= x < COLS and 0 <= y < ROWS and maze[y][x] != 2

# Game loop
clock = pygame.time.Clock()
running = True
while running:
    clock.tick(FPS)
    screen.fill(BLACK)

    # Event handling
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    # Movement
    keys = pygame.key.get_pressed()
    new_x, new_y = pacman_x, pacman_y
    if keys[pygame.K_LEFT]:
        new_x -= 1
    elif keys[pygame.K_RIGHT]:
        new_x += 1
    elif keys[pygame.K_UP]:
        new_y -= 1
    elif keys[pygame.K_DOWN]:
        new_y += 1

    # Warp tunnel
    if new_x < 0:
        new_x = COLS - 1
    elif new_x >= COLS:
        new_x = 0

    if can_move(new_x, new_y):
        pacman_x, pacman_y = new_x, new_y

    # Eat dot or power pellet
    if maze[pacman_y][pacman_x] == 1:
        maze[pacman_y][pacman_x] = 0
    elif maze[pacman_y][pacman_x] == 3:
        maze[pacman_y][pacman_x] = 0
        power_up_active = True
        power_up_timer = POWER_UP_DURATION

    # Ghost movement
    directions = []
    if power_up_active:
        if ghost_x < pacman_x and can_move(ghost_x - 1, ghost_y): directions.append((-1, 0))
        if ghost_x > pacman_x and can_move(ghost_x + 1, ghost_y): directions.append((1, 0))
        if ghost_y < pacman_y and can_move(ghost_x, ghost_y - 1): directions.append((0, -1))
        if ghost_y > pacman_y and can_move(ghost_x, ghost_y + 1): directions.append((0, 1))
    else:
        if can_move(ghost_x - 1, ghost_y): directions.append((-1, 0))
        if can_move(ghost_x + 1, ghost_y): directions.append((1, 0))
        if can_move(ghost_x, ghost_y - 1): directions.append((0, -1))
        if can_move(ghost_x, ghost_y + 1): directions.append((0, 1))
    if directions:
        dx, dy = random.choice(directions)
        ghost_x += dx
        ghost_y += dy

    # Power-up timer
    if power_up_active:
        power_up_timer -= 1
        if power_up_timer <= 0:
            power_up_active = False

    # Collision
    if pacman_x == ghost_x and pacman_y == ghost_y:
        if power_up_active:
            ghost_x, ghost_y = ghost_home_x, ghost_home_y
        else:
            draw_text("Game Over!", RED, WIDTH // 2 - 100, HEIGHT // 2 - 20)
            pygame.display.flip()
            pygame.time.wait(2000)
            running = False
            continue

    # Draw maze
    for y in range(ROWS):
        for x in range(COLS):
            rect = pygame.Rect(x * TILE_SIZE, y * TILE_SIZE, TILE_SIZE, TILE_SIZE)
            if maze[y][x] == 2:
                pygame.draw.rect(screen, BLUE, rect)
            elif maze[y][x] == 1:
                pygame.draw.circle(screen, WHITE, rect.center, 4)
            elif maze[y][x] == 3:
                pygame.draw.circle(screen, PURPLE, rect.center, 6)

    # Draw Pac-Man
    pygame.draw.circle(
        screen,
        YELLOW,
        (pacman_x * TILE_SIZE + TILE_SIZE // 2, pacman_y * TILE_SIZE + TILE_SIZE // 2),
        TILE_SIZE // 2 - 2
    )

    # Draw Ghost
    ghost_color = BLUE if power_up_active else RED
       # Draw Pac-Man
    pygame.draw.circle(
        screen,
        YELLOW,
        (pacman_x * TILE_SIZE + TILE_SIZE // 2, pacman_y * TILE_SIZE + TILE_SIZE // 2),
        TILE_SIZE // 2 - 2
    )

    # Draw Ghost
    ghost_color = BLUE if power_up_active else RED
    pygame.draw.circle(
        screen,
        ghost_color,
        (ghost_x * TILE_SIZE + TILE_SIZE // 2, ghost_y * TILE_SIZE + TILE_SIZE // 2),
        TILE_SIZE // 2 - 2
    )

    # Update display
    pygame.display.flip()

# Quit game
pygame.quit()
sys.exit()
