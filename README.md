# Python-Project
"""
Gold & Diamond Miner - Prototype (single-file Pygame)
Ngôn ngữ: Python 3.x
Thư viện: pygame

Mô tả:

Game thể loại 'đào vàng và kim cương' kết hợp câu đố học tập.

Mỗi màn (level) là một bản đồ lưới lòng đất. Người chơi có thể đi lại và đào ô.

Mục tiêu màn: giải 1 câu đố hoặc chuỗi nhiệm vụ liên quan kiến thức học để mở cửa hoặc gỡ chướng ngại.

Khi trả lời đúng, cánh cửa mở hoặc vật phẩm xuất hiện => qua màn.

Câu hỏi ban đầu đơn giản, màn sau phức tạp hơn (kết hợp nhiều kiến thức).

Phần thưởng: điểm (points) thu được khi nhặt vàng/kim cương hoặc trả lời đúng -> đổi quà ở cửa hàng.

Đồ hoạ: phong cách hiện đại, đơn giản, dùng hình chữ nhật và font đẹp để giữ "bình dị".

Nền tảng: mọi máy chạy Python + pygame.


Hướng dẫn chạy:

1. Cài pygame: pip install pygame


2. Chạy: python Gold_and_Diamond_Miner.py



Lưu ý: Đây là prototype tập trung vào cơ chế. Bạn có thể thay sprite, âm thanh, bản đồ để hoàn thiện.

"""

import pygame
import sys
import random
import textwrap
from dataclasses import dataclass, field

==========================

Config

==========================

SCREEN_W, SCREEN_H = 960, 640
FPS = 60
TILE = 48  # grid size
GRID_W = 14
GRID_H = 10

FONT_NAME = None

Colors

WHITE = (255,255,255)
BLACK = (10,10,10)
GRAY = (200,200,200)
DARK = (30,30,30)
GOLD = (212,175,55)
DIAMOND = (100,220,255)
BROWN = (139,69,19)
GREEN = (80,180,100)

==========================

Game Data Structures

==========================

@dataclass
class Tile:
x:int
y:int
dug:bool=False
contains:str=None  # 'gold','diamond','rock', None

@dataclass
class Player:
x:int=1
y:int=1
points:int=0
inventory:dict=field(default_factory=lambda: {'gold':0,'diamond':0,'gems':0})

@dataclass
class Level:
id:int
name:str
grid:list  # 2D list of Tile
entrance:tuple
exit:tuple
question:str
answer:str
hint:str
required_items:dict = field(default_factory=dict)
# required_items can be used to require collecting items to open door

==========================

Helper: Questions bank (sample)

Later levels combine knowledge (example)

==========================

LEVELS = []

Simple helper to create an empty grid

def make_grid(w,h,entrance=(1,1),exit=(w-2,h-2),seed=None):
if seed: random.seed(seed)
grid = [[Tile(x=i,y=j,dug=False) for j in range(h)] for i in range(w)]
# Scatter some gold/diamond/rock
for i in range(w):
for j in range(h):
r = random.random()
if (i,j)==entrance or (i,j)==exit:
grid[i][j].dug = True
grid[i][j].contains = None
continue
if r < 0.06:
grid[i][j].contains = 'diamond'
elif r < 0.18:
grid[i][j].contains = 'gold'
elif r < 0.35:
grid[i][j].contains = 'rock'
else:
grid[i][j].contains = None
return grid

Create example levels with increasing question complexity

LEVELS.append(Level(
id=1,
name='Bản đồ K1 - Làm quen',
grid=make_grid(GRID_W,GRID_H,seed=1),
entrance=(1,1),
exit=(GRID_W-2, GRID_H-2),
question='Tổng của 2 và 3 là bao nhiêu?',
answer='5',
hint='Phép cộng cơ bản'
))

LEVELS.append(Level(
id=2,
name='Bản đồ K2 - Khoan sâu hơn',
grid=make_grid(GRID_W,GRID_H,seed=5),
entrance=(1,1),
exit=(GRID_W-2, GRID_H-2),
question='Nếu tam giác có hai cạnh bằng 3 và 4, diện tích khi góc giữa hai cạnh là 90° là bao nhiêu? (làm tròn nếu cần)',
answer=str(3*4/2),
hint='Sử dụng công thức 1/2 * a * b * sin(C)'
))

LEVELS.append(Level(
id=3,
name='Bản đồ K3 - Kết hợp kiến thức',
grid=make_grid(GRID_W,GRID_H,seed=9),
entrance=(1,1),
exit=(GRID_W-2, GRID_H-2),
question=('Bạn có một đoạn văn ngắn: "Trong vườn có 5 cây, mỗi cây có 12 quả. Bạn thu hoạch 1/3 số quả"\n'
'Hỏi: sau khi thu hoạch, còn lại bao nhiêu quả? (cần tính đầy đủ)\n'
'Gợi ý: kết hợp phép toán với đọc hiểu.'),
answer=str(int(512 - (512)//3)),
hint='Tính tổng quả rồi trừ 1/3'
))

LEVELS.append(Level(
id=4,
name='Bản đồ K4 - Chuỗi nhiệm vụ',
grid=make_grid(GRID_W,GRID_H,seed=15),
entrance=(1,1),
exit=(GRID_W-2, GRID_H-2),
question=('Chuỗi: 1) Viết công thức tính diện tích hình chữ nhật.\n'
'2) Nếu chiều dài = 8 và chiều rộng = 3, diện tích là bao nhiêu?\n'
'Nhập đáp án của bước 2.'),
answer=str(8*3),
hint='A = dài * rộng'
))

More levels can be appended

==========================

Pygame UI & Game Logic

==========================

class Game:
def init(self):
pygame.init()
self.screen = pygame.display.set_mode((SCREEN_W, SCREEN_H))
pygame.display.set_caption('Gold & Diamond Miner - Prototype')
self.clock = pygame.time.Clock()
self.font = pygame.font.SysFont(FONT_NAME, 20)
self.bigfont = pygame.font.SysFont(FONT_NAME, 28, bold=True)

# Game state  
    self.level_index = 0  
    self.level = None  
    self.player = Player()  
    self.load_level(self.level_index)  
    self.msg = ''  
    self.show_question = False  
    self.answer_input = ''  
    self.input_active = False  
    self.message_timer = 0  
    self.shop_open = False  

def load_level(self, idx):  
    if idx < 0 or idx >= len(LEVELS):  
        print('No more levels')  
        self.quit()  
    self.level = LEVELS[idx]  
    self.player = Player(x=self.level.entrance[0], y=self.level.entrance[1])  
    self.show_question = False  
    self.answer_input = ''  
    self.input_active = False  
    print(f'Loaded level {self.level.name}')  

def quit(self):  
    pygame.quit()  
    sys.exit()  

def draw_grid(self):  
    # left side for grid  
    grid_surface = pygame.Surface((TILE*GRID_W, TILE*GRID_H))  
    grid_surface.fill(DARK)  
    for i in range(GRID_W):  
        for j in range(GRID_H):  
            tile = self.level.grid[i][j]  
            rect = pygame.Rect(i*TILE, j*TILE, TILE, TILE)  
            # ground  
            if tile.dug:  
                pygame.draw.rect(grid_surface, BROWN, rect)  
            else:  
                pygame.draw.rect(grid_surface, GRAY, rect)  
            # contents (only visible when dug)  
            if tile.dug and tile.contains:  
                if tile.contains == 'gold':  
                    pygame.draw.circle(grid_surface, GOLD, rect.center, TILE//4)  
                elif tile.contains == 'diamond':  
                    pygame.draw.polygon(grid_surface, DIAMOND, [  
                        (rect.centerx, rect.top+6),  
                        (rect.right-6, rect.centery),  
                        (rect.centerx, rect.bottom-6),  
                        (rect.left+6, rect.centery)  
                    ])  
                elif tile.contains == 'rock':  
                    pygame.draw.circle(grid_surface, DARK, rect.center, TILE//5)  
            # Entrance/Exit markers  
            if (i,j) == self.level.entrance:  
                pygame.draw.rect(grid_surface, GREEN, rect, 3)  
            if (i,j) == self.level.exit:  
                pygame.draw.rect(grid_surface, WHITE, rect, 3)  
            # grid lines  
            pygame.draw.rect(grid_surface, BLACK, rect, 1)  
    # player  
    px = self.player.x*TILE + TILE//2  
    py = self.player.y*TILE + TILE//2  
    pygame.draw.circle(grid_surface, (220,100,100), (px,py), TILE//3)  

    self.screen.blit(grid_surface, (20,20))  

def draw_ui(self):  
    # right panel  
    panel_x = TILE*GRID_W + 40  
    panel_w = SCREEN_W - panel_x - 20  
    panel_rect = pygame.Rect(panel_x, 20, panel_w, SCREEN_H-40)  
    pygame.draw.rect(self.screen, (245,245,245), panel_rect)  
    pygame.draw.rect(self.screen, BLACK, panel_rect, 2)  

    # Level title  
    self.screen.blit(self.bigfont.render(self.level.name, True, BLACK), (panel_x+10, 30))  

    # Player info  
    info_y = 80  
    self.screen.blit(self.font.render(f'Điểm: {self.player.points}', True, BLACK), (panel_x+10, info_y))  
    self.screen.blit(self.font.render(f'Vàng: {self.player.inventory["gold"]}  Kim cương: {self.player.inventory["diamond"]}', True, BLACK), (panel_x+10, info_y+26))  

    # Instructions  
    inst_y = info_y+70  
    inst_lines = [  
        'Phím di chuyển: W A S D hoặc mũi tên',  
        'Phím E: Đào ô (nếu chưa đào).',  
        'Phím Q: Kiểm tra câu đố (mở hộp trả lời).',  
        'Phím H: Gợi ý câu hỏi.',  
        'Phím P: Mở cửa hàng đổi điểm.',  
        'Mục tiêu: giải câu đố để mở cửa ra cửa exit.'  
    ]  
    for i,l in enumerate(inst_lines):  
        self.screen.blit(self.font.render(l, True, BLACK), (panel_x+10, inst_y + 22*i))  

    # Message  
    if self.msg:  
        self.screen.blit(self.font.render(self.msg, True, (100,20,20)), (panel_x+10, SCREEN_H-80))  

    # Shop button (simple)  
    pygame.draw.rect(self.screen, (230,230,230), (panel_x+10, SCREEN_H-140, 120, 36))  
    self.screen.blit(self.font.render('Mở cửa hàng (P)', True, BLACK), (panel_x+15, SCREEN_H-132))  

def open_shop(self):  
    self.shop_open = True  
    # simple shop items: extra pickaxe (faster digging), hint, points->gems  
    while self.shop_open:  
        for event in pygame.event.get():  
            if event.type == pygame.QUIT:  
                self.quit()  
            if event.type == pygame.KEYDOWN:  
                if event.key == pygame.K_p or event.key == pygame.K_ESCAPE:  
                    self.shop_open = False  
        self.screen.fill((30,30,40))  
        self.screen.blit(self.bigfont.render('Cửa hàng đổi điểm', True, WHITE), (40,40))  
        y = 120  
        items = [  
            ('Mua gợi ý (10 điểm)', 10),  
            ('Mua thiết bị khoan (50 điểm)', 50),  
            ('Đổi 100 điểm -> 1 kim cương', 100)  
        ]  
        for it, cost in items:  
            self.screen.blit(self.font.render(f'{it} - Giá: {cost}', True, WHITE), (40,y))  
            y += 36  
        self.screen.blit(self.font.render('Nhấn P hoặc ESC để thoát', True, WHITE), (40, SCREEN_H-60))  
        pygame.display.flip()  
        self.clock.tick(FPS)  
    self.msg = 'Đã đóng cửa hàng.'  
    self.message_timer = 120  

def dig(self, tx, ty):  
    if 0<=tx<GRID_W and 0<=ty<GRID_H:  
        tile = self.level.grid[tx][ty]  
        if not tile.dug:  
            tile.dug = True  
            # reveal  
            if tile.contains == 'gold':  
                self.player.inventory['gold'] += 1  
                self.player.points += 5  
                self.msg = 'Bạn tìm thấy VÀNG! (+5 điểm)'  
            elif tile.contains == 'diamond':  
                self.player.inventory['diamond'] += 1  
                self.player.points += 15  
                self.msg = 'Bạn tìm thấy KIM CƯƠNG! (+15 điểm)'  
            elif tile.contains == 'rock':  
                self.msg = 'Chỉ là đá.'  
            else:  
                self.msg = 'Chỉ đất trống.'  
            self.message_timer = 120  

def try_answer(self, text):  
    # Basic normalization  
    user = text.strip().lower()  
    ans = self.level.answer.strip().lower()  
    if user == ans:  
        # success: open exit (we'll mark exit tile contains = None and dug)  
        ex = self.level.exit  
        self.level.grid[ex[0]][ex[1]].dug = True  
        self.msg = 'Trả lời đúng! Cửa đã mở — tiến về phía exit để qua màn.'  
        self.player.points += 20  
        self.message_timer = 180  
        return True  
    else:  
        self.msg = 'Sai đáp án. Thử lại.'  
        self.message_timer = 120  
        return False  

def handle_events(self):  
    for event in pygame.event.get():  
        if event.type == pygame.QUIT:  
            self.quit()  
        if event.type == pygame.KEYDOWN:  
            if self.input_active:  
                if event.key == pygame.K_BACKSPACE:  
                    self.answer_input = self.answer_input[:-1]  
                elif event.key == pygame.K_RETURN:  
                    # submit  
                    self.try_answer(self.answer_input)  
                    self.answer_input = ''  
                    self.input_active = False  
                    self.show_question = False  
                else:  
                    if len(event.unicode) > 0:  
                        self.answer_input += event.unicode  
                continue  

            if event.key in (pygame.K_w, pygame.K_UP):  
                self.move_player(0,-1)  
            if event.key in (pygame.K_s, pygame.K_DOWN):  
                self.move_player(0,1)  
            if event.key in (pygame.K_a, pygame.K_LEFT):  
                self.move_player(-1,0)  
            if event.key in (pygame.K_d, pygame.K_RIGHT):  
                self.move_player(1,0)  
            if event.key == pygame.K_e:  
                # dig at facing tile (same tile for simplicity)  
                self.dig(self.player.x, self.player.y)  
            if event.key == pygame.K_q:  
                self.show_question = True  
                self.input_active = True  
                self.answer_input = ''  
            if event.key == pygame.K_h:  
                self.msg = f'Gợi ý: {self.level.hint}'  
                self.message_timer = 180  
            if event.key == pygame.K_p:  
                self.open_shop()  

def move_player(self, dx, dy):  
    nx = self.player.x + dx  
    ny = self.player.y + dy  
    if 0 <= nx < GRID_W and 0 <= ny < GRID_H:  
        self.player.x = nx  
        self.player.y = ny  
        # stepping onto dug tile with contents auto collect if still present  
        tile = self.level.grid[nx][ny]  
        if tile.dug and tile.contains:  
            if tile.contains == 'gold':  
                # already counted in dig, but allow picking up if dug earlier  
                pass  
        # check exit  
        if (nx,ny) == self.level.exit and self.level.grid[nx][ny].dug:  
            # player reached open exit -> next level  
            self.msg = 'Bạn đã qua màn! Chuẩn bị sang màn tiếp theo.'  
            self.message_timer = 180  
            pygame.time.set_timer(pygame.USEREVENT+1, 700)  

def update(self):  
    # message timer  
    if self.message_timer > 0:  
        self.message_timer -= 1  
        if self.message_timer == 0:  
            self.msg = ''  

def draw_question_overlay(self):  
    # semi transparent overlay  
    s = pygame.Surface((SCREEN_W, SCREEN_H), pygame.SRCALPHA)  
    s.fill((10,10,10,160))  
    self.screen.blit(s, (0,0))  
    w = SCREEN_W * 0.7  
    h = SCREEN_H * 0.6  
    x = (SCREEN_W-w)//2  
    y = (SCREEN_H-h)//2  
    rect = pygame.Rect(x,y,w,h)  
    pygame.draw.rect(self.screen, (250,250,250), rect)  
    pygame.draw.rect(self.screen, BLACK, rect, 2)  
    # question text  
    wrapped = textwrap.fill(self.level.question, width=60)  
    lines = wrapped.split('\n')  
    ty = y+20  
    self.screen.blit(self.bigfont.render('Câu đố / Nhiệm vụ', True, BLACK), (x+20, ty))  
    ty += 40  
    for l in lines:  
        self.screen.blit(self.font.render(l, True, BLACK), (x+20, ty))  
        ty += 26  
    # input box  
    pygame.draw.rect(self.screen, WHITE, (x+20, y+h-120, w-40, 36))  
    pygame.draw.rect(self.screen, BLACK, (x+20, y+h-120, w-40, 36), 2)  
    self.screen.blit(self.font.render(self.answer_input, True, BLACK), (x+26, y+h-114))  
    self.screen.blit(self.font.render('Nhập đáp án và Enter để nộp', True, BLACK), (x+20, y+h-80))  
    self.screen.blit(self.font.render('Esc để đóng', True, BLACK), (x+w-120, y+h-80))  

def run(self):  
    running = True  
    while running:  
        for event in pygame.event.get():  
            if event.type == pygame.QUIT:  
                running = False  
            if event.type == pygame.USEREVENT+1:  
                # next level trigger  
                pygame.time.set_timer(pygame.USEREVENT+1, 0)  
                self.level_index += 1  
                if self.level_index >= len(LEVELS):  
                    self.msg = 'Bạn đã hoàn thành tất cả màn! Xin chúc mừng.'  
                    running = False  
                else:  
                    self.load_level(self.level_index)  
        if not running:  
            break  
        self.handle_events()  
        self.update()  

        # draw  
        self.screen.fill((50,50,60))  
        self.draw_grid()  
        self.draw_ui()  
        if self.show_question:  
            self.draw_question_overlay()  

        pygame.display.flip()  
        self.clock.tick(FPS)  
    pygame.quit()

if name == 'main':
game = Game()
game.run()
