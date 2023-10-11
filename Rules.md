### Rules
 1. Two players take turns placing stones of their color on an intersection of the board, and the game ends when one player manages to align five stones. Sometimes, only an alignment of 5 can win, and sometimes 5 or more is okay. In the context of this projet, we will consider 5 or more to be a win. 
	
		5목 승리, 장목(6목이상) 착수가능하고 승리조건 성립

2. Gomoku will be played on a 19x19 Goban, without limit to the number of stones. 
	
		19x19바둑판, 돌 제한 없음

3. There are a great many additional rules to Gomoku aimed at making the game more fair and more interesting. 

		자유형, 표준, 일반, 렌주

4. Capture (As in the Ninuki-renju or Pente variants) : You can remove a pair of your opponent’s stones from the board by flanking them with your own stones. 
	- This rule adds a win condition : If you manage to capture ten of your opponent’s stones, you win the game. 

			따내기가능: 2돌일 때만 가능, 2돌 이상 이하 따내기 불가, 따내기 자리 착수가능

5. Endgame Capture: 
	- A player who manages to line up five stones wins only if the opponent cannot break this line by capturing a pair. 

			오목을 만들고 상대가 바로 따내기가 가능하면 승리성립되지 않음
			
	- If the player has already lost four pairs and the opponent can capture one more, the opponent wins by capture. 
		
			10돌 이상 따내면 승리


6. No double-threes : It is forbidden to play a move that introduces two free-three alignments, which would guarantee a win by alignment
		
		3-3금지(떨어진 것도 포함, 한 쪽이라도 막혀있지 않은 경우), 2돌 이상 따내면서 3-3은 착수 가능
