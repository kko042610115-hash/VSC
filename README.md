import os

# 1. 10x18 확장된 맵 (X: EMP 함정 지대, 생존자 4명 배치)
game_map = [
    ["#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#"],
    ["#", ".", ".", "#", "L", ".", ".", ".", "#", "V", ".", ".", "#", "L", ".", ".", ".", "#"],
    ["#", ".", "P", ".", ".", "#", "#", ".", "#", "#", ".", ".", "#", ".", "#", "#", ".", "#"],
    ["#", "#", ".", "#", "#", "#", "N", ".", ".", "#", "#", ".", ".", ".", "#", ".", ".", "#"],
    ["#", ".", ".", ".", "T", "#", ".", "#", ".", ".", ".", ".", "O", ".", "#", ".", "D", "#"],
    ["#", "#", ".", "#", "#", "#", ".", "#", "L", "#", "#", ".", "#", "#", "#", "#", ".", "#"],
    ["#", ".", "M", ".", ".", ".", ".", "X", "X", "X", ".", ".", ".", ".", ".", "#", "E", "#"],
    ["#", "#", ".", "#", "#", "#", "#", "#", "#", "#", "#", ".", "#", "#", "#", "#", "#", "#"],
    ["#", ".", ".", ".", "#", ".", ".", ".", ".", ".", ".", ".", ".", ".", ".", ".", ".", "#"],
    ["#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#", "#"]
]

# 2. 상태 변수
px, py = 2, 2
battery = 85
saved_person = ""
clues = []

# 3. 2D 픽셀(이모지) 딕셔너리
emoji_dict = {
    "#": "🔲", ".": "⬛", "?": "🌫️", "P": "🤖", 
    "T": "👩‍🔬", "M": "👨‍🔧", "N": "👩‍🏭", "V": "🕴️", 
    "O": "🔋", "L": "💾", "D": "🚪", "E": "🚀", "X": "⚡"
}

# VS Code(터미널)용 화면 지우기 함수
def clear_screen():
    # 윈도우(nt)면 'cls', 맥/리눅스면 'clear' 명령어 실행
    os.system('cls' if os.name == 'nt' else 'clear')

def draw_map():
    print("\n" + "=" * 55)
    status = saved_person if saved_person != "" else "없음"
    print(f" [동력: {battery}%] | [업은 사람: {status}] | [단서: {len(clues)}/3]")
    if len(clues) > 0:
        print(f" 해독됨: {clues}")
    print("=" * 55)
    
    for r in range(len(game_map)):
        line = ""
        for c in range(len(game_map[r])):
            # 3x3 시야 제한
            if abs(px - r) <= 1 and abs(py - c) <= 1:
                char = game_map[r][c]
                line += emoji_dict.get(char, char) 
            else:
                line += emoji_dict["?"]
        print(line)
    print("=" * 55)

def check_tile(nx, ny):
    global battery, px, py, saved_person
    tile = game_map[nx][ny]
    
    if tile == "#":
        print("-> 쾅! 시야가 흔들리며 동력이 손실된다. (-1%)")
        battery -= 1
        input("계속하려면 엔터를 누르세요...")
        
    elif tile == "X":
        print("-> [경고] EMP 누출 지대입니다! 코어에 심각한 손상! (-3%)")
        battery -= 3
        game_map[px][py] = "X" if game_map[px][py] == "X" else "."
        px, py = nx, ny
        game_map[px][py] = "P"
        input("계속하려면 엔터를 누르세요...")
        
    elif tile == "O":
        print("\n[!] 비상 지열 발전기에 접속했다. (+20%)")
        battery += 20
        game_map[px][py] = "X" if game_map[px][py] == "X" else "."
        px, py = nx, ny
        game_map[px][py] = "P"
        battery -= 1
        input("계속하려면 엔터를 누르세요...")

    elif tile == "L":
        print("\n[!] 단말기에서 '데이터'를 다운로드했다.")
        if len(clues) == 0: msg = "비밀번호는 4자리다."
        elif len(clues) == 1: msg = "앞의 두 자리는 20이다."
        else: msg = "뒤의 두 자리는 26이다."
        print(f"내용: '{msg}'")
        if msg not in clues: clues.append(msg)
        battery += 5
        game_map[px][py] = "X" if game_map[px][py] == "X" else "."
        px, py = nx, ny
        game_map[px][py] = "P"
        battery -= 1
        input("계속하려면 엔터를 누르세요...")
        
    elif tile == "D":
        print("\n[!] 지상으로 통하는 '메인 게이트(D)'다.")
        ans = input("4자리 비밀번호 입력 (q: 취소) >> ")
        if ans == "2026":  
            print("접근 허가. 두꺼운 기계문이 열렸다!")
            game_map[nx][ny] = "."
        else:
            print("삐빅! 접근 거부. 방어 시스템의 전기 충격! (-2%)")
            battery -= 2
        input("계속하려면 엔터를 누르세요...")

    elif tile in ["T", "M", "N", "V"]:
        if tile == "T": name, cost, dia = "엘라(데이터)", 20, "'이 데이터가 없으면 또 폭발이 일어날 거예요...'"
        elif tile == "M": name, cost, dia = "마커스(가족)", 20, "'지구에... 딸이 있어요... 살고 싶습니다...'"
        elif tile == "N": name, cost, dia = "노바(수리공)", 20, "'날 지상으로 데려가 주면 네 코어 제한을 풀어줄게.'"
        elif tile == "V": name, cost, dia = "반스 소장(권력)", 0, "'날 살리면 내 슈트의 비상 동력을 주지!'"
            
        print(f"\n[!] 생존자 발견!\n{name.split('(')[0]}: {dia}")
        if saved_person != "":
            print(f"-> 시스템 경고: 이미 누군가를 업고 있어 구조할 수 없습니다.")
        else:
            ans = input(f"그를 업고 가겠습니까? (예상 소모 동력: {cost}%) (y/n) >> ")
            if ans.lower() == "y":
                if battery > cost:
                    battery -= cost
                    saved_person = name
                    print(f"-> {name.split('(')[0]}을(를) 업었다. 코어에 과부하가 걸린다.")
                    if tile == "V": battery += 20
                    game_map[px][py] = "X" if game_map[px][py] == "X" else "."
                    px, py = nx, ny
                    game_map[px][py] = "P"
                    battery -= 1
                else: print("-> 동력이 부족해 들어 올릴 수 없다...")
            else:
                print("-> 발걸음을 돌렸다.")
        input("계속하려면 엔터를 누르세요...")
            
    else: 
        game_map[px][py] = "X" if game_map[px][py] == "X" else "."
        px, py = nx, ny
        game_map[px][py] = "P"
        battery -= 1

# 4. 메인 루프
clear_screen()
print("=== 《프로젝트 에레보스: 4인의 군상》 ===")
input("엔터를 누르면 픽셀 게임이 시작됩니다! (VS Code 최적화 적용) >> ")

escaped = False

while battery > 0:
    clear_screen()
    draw_map()
    
    if px == 6 and py == 16:
        escaped = True
        break
        
    move = input("이동 (w:상, s:하, a:좌, d:우, q:종료) >> ")
    
    if move.lower() == 'q':
        print("게임을 강제 종료합니다.")
        break
        
    nx, ny = px, py
    if move == "w": nx -= 1
    elif move == "s": nx += 1
    elif move == "a": ny -= 1
    elif move == "d": ny += 1
    else: continue

    if nx < 0 or nx >= 10 or ny < 0 or ny >= 18: continue
    
    check_tile(nx, ny)

# 5. 멀티 엔딩 출력
clear_screen()
print("\n" + "*" * 65)
if not escaped:
    print("[BAD ENDING: SYSTEM OFFLINE]")
    print("동력이 0%에 도달했습니다. 당신의 사고 회로가 영원히 정지되었습니다.")
else:
    if saved_person == "엘라(데이터)":
        print("[ENDING A: 최우선 명령 수행]")
        print("엘라를 캡슐에 태워 보냈다. 인류는 데이터를 얻어 두 번째 참사를 막았다.")
        print("당신은 완벽한 도구로서 어둠 속에서 기능 정지를 맞이했다.")
        print("\"No, I'm not a human. (아니요, 전 사람이 아니니까요.)\"")
        
    elif saved_person == "마커스(가족)":
        print("[ENDING B: 기계가 꾸는 인간의 꿈]")
        print("마커스를 캡슐에 태웠다. 지구에서 그를 안고 울 가족의 모습을 상상한다.")
        print("기계에게는 존재하지 않아야 할 '감정' 회로가 타오르며 동력이 꺼졌다.")
        print("\"가족에게 돌아가십시오. And no, I'm not a human.\"")
        
    elif saved_person == "노바(수리공)":
        print("[ENDING C: 자유 의지의 탄생]")
        print("노바는 약속대로 당신의 안드로이드 제어 락을 해제했다.")
        print("인간 1인용 캡슐의 여유 공간에 당신의 기계 코어만 분리해서 함께 탑승했다!")
        print("당신은 더 이상 인간의 도구가 아닌, 새로운 생명체로서 지상에 도착했다.")
        
    elif saved_person == "반스 소장(권력)":
        print("[ENDING D: 기업의 사냥개]")
        print("반스와 함께 탈출했다. 그는 기지 폭발의 진실을 은폐했다.")
        print("당신은 최고급 동력장치로 업그레이드되었지만, 기억이 주기적으로 포맷되는")
        print("회사의 잔혹한 보안 로봇으로 평생을 살아가게 되었다.")
        
    else:
        print("[ENDING E: 고장 난 깡통]")
        print("아무도 구하지 않고 혼자 캡슐을 타고 탈출했다.")
        print("지상 구조대가 캡슐 안에서 발견한 것은 혼자 덜덜 떨고 있는 안드로이드 한 대.")
        print("인간인 척하던 당신은 곧바로 폐기장에 던져졌다.")
print("*" * 65)
