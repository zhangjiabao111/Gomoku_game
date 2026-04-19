<script setup lang="ts">
import { ref, computed } from 'vue'

type Player = 'black' | 'white' | null
interface Move {
  row: number
  col: number
  player: Player
}

const BOARD_SIZE = 15
const CELL_SIZE = 40
const PIECE_SIZE = 36

const board = ref<Player[][]>(
  Array(BOARD_SIZE).fill(null).map(() => Array(BOARD_SIZE).fill(null))
)
const currentPlayer = ref<Player>('black')
const gameOver = ref(false)
const winner = ref<Player>(null)
const moveHistory = ref<Move[]>([])

const currentPlayerText = computed(() => {
  return currentPlayer.value === 'black' ? '黑棋' : '白棋'
})

const canUndo = computed(() => {
  return moveHistory.value.length > 0 && !gameOver.value
})

const initGame = () => {
  board.value = Array(BOARD_SIZE).fill(null).map(() => Array(BOARD_SIZE).fill(null))
  currentPlayer.value = 'black'
  gameOver.value = false
  winner.value = null
  moveHistory.value = []
}

const checkWin = (row: number, col: number, player: Player): boolean => {
  const directions = [
    [0, 1],
    [1, 0],
    [1, 1],
    [1, -1]
  ]

  for (const [dx, dy] of directions) {
    let count = 1

    for (let i = 1; i < 5; i++) {
      const newRow = row + i * dx
      const newCol = col + i * dy
      if (
        newRow >= 0 && newRow < BOARD_SIZE &&
        newCol >= 0 && newCol < BOARD_SIZE &&
        board.value[newRow][newCol] === player
      ) {
        count++
      } else {
        break
      }
    }

    for (let i = 1; i < 5; i++) {
      const newRow = row - i * dx
      const newCol = col - i * dy
      if (
        newRow >= 0 && newRow < BOARD_SIZE &&
        newCol >= 0 && newCol < BOARD_SIZE &&
        board.value[newRow][newCol] === player
      ) {
        count++
      } else {
        break
      }
    }

    if (count >= 5) {
      return true
    }
  }

  return false
}

const placePiece = (row: number, col: number) => {
  if (gameOver.value || board.value[row][col] !== null) {
    return
  }

  board.value[row][col] = currentPlayer.value
  moveHistory.value.push({ row, col, player: currentPlayer.value })

  if (checkWin(row, col, currentPlayer.value)) {
    gameOver.value = true
    winner.value = currentPlayer.value
    return
  }

  currentPlayer.value = currentPlayer.value === 'black' ? 'white' : 'black'
}

const undoMove = () => {
  if (!canUndo.value) {
    return
  }

  const lastMove = moveHistory.value.pop()
  if (lastMove) {
    board.value[lastMove.row][lastMove.col] = null
    currentPlayer.value = lastMove.player
  }
}

const isStarPoint = (row: number, col: number): boolean => {
  const starPositions = [3, 7, 11]
  return starPositions.includes(row) && starPositions.includes(col)
}
</script>

<template>
  <div class="game-container">
    <div class="game-header">
      <h1 class="game-title">五子棋</h1>
      <div class="game-status">
        <template v-if="gameOver">
          <span class="winner-text">{{ winner === 'black' ? '黑棋' : '白棋' }}获胜！</span>
        </template>
        <template v-else>
          <span class="current-player">
            当前回合：<span :class="['player-indicator', currentPlayer]">{{ currentPlayerText }}</span>
          </span>
        </template>
      </div>
    </div>

    <div class="board-wrapper">
      <div 
        class="board"
        :style="{ 
          width: (BOARD_SIZE - 1) * CELL_SIZE + 'px', 
          height: (BOARD_SIZE - 1) * CELL_SIZE + 'px' 
        }"
      >
        <div class="grid-lines">
          <div 
            v-for="i in BOARD_SIZE - 1" 
            :key="'h-' + i" 
            class="horizontal-line"
            :style="{ top: i * CELL_SIZE + 'px' }"
          ></div>
          <div 
            v-for="i in BOARD_SIZE - 1" 
            :key="'v-' + i" 
            class="vertical-line"
            :style="{ left: i * CELL_SIZE + 'px' }"
          ></div>
        </div>

        <div 
          v-for="i in BOARD_SIZE" 
          :key="'star-' + i"
          class="star-point"
          v-if="isStarPoint(i - 1, 3)"
          :style="{ 
            top: (i - 1) * CELL_SIZE + 'px', 
            left: 3 * CELL_SIZE + 'px' 
          }"
        ></div>
        <div 
          v-for="i in BOARD_SIZE" 
          :key="'star2-' + i"
          class="star-point"
          v-if="isStarPoint(i - 1, 7)"
          :style="{ 
            top: (i - 1) * CELL_SIZE + 'px', 
            left: 7 * CELL_SIZE + 'px' 
          }"
        ></div>
        <div 
          v-for="i in BOARD_SIZE" 
          :key="'star3-' + i"
          class="star-point"
          v-if="isStarPoint(i - 1, 11)"
          :style="{ 
            top: (i - 1) * CELL_SIZE + 'px', 
            left: 11 * CELL_SIZE + 'px' 
          }"
        ></div>

        <div 
          v-for="row in BOARD_SIZE" 
          :key="'row-' + row"
          class="click-area"
        >
          <div 
            v-for="col in BOARD_SIZE" 
            :key="'col-' + col"
            class="intersection"
            :class="{ 
              'has-piece': board[row - 1][col - 1] !== null,
              'can-click': !gameOver && board[row - 1][col - 1] === null
            }"
            :style="{ 
              top: (row - 1) * CELL_SIZE + 'px', 
              left: (col - 1) * CELL_SIZE + 'px' 
            }"
            @click="placePiece(row - 1, col - 1)"
          >
            <div 
              v-if="board[row - 1][col - 1]" 
              :class="['piece', board[row - 1][col - 1]!]"
              :style="{ width: PIECE_SIZE + 'px', height: PIECE_SIZE + 'px' }"
            ></div>
          </div>
        </div>
      </div>
    </div>

    <div class="game-controls">
      <button 
        class="btn btn-restart" 
        @click="initGame"
      >
        重新开始
      </button>
      <button 
        class="btn btn-undo" 
        @click="undoMove"
        :disabled="!canUndo"
      >
        悔棋
      </button>
    </div>
  </div>
</template>

<style scoped>
.game-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.game-header {
  text-align: center;
  margin-bottom: 20px;
}

.game-title {
  font-size: 2.5rem;
  font-weight: bold;
  color: #2c3e50;
  margin-bottom: 15px;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
}

.game-status {
  font-size: 1.2rem;
  padding: 10px 30px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 25px;
  color: white;
  font-weight: 600;
}

.winner-text {
  font-size: 1.4rem;
  animation: pulse 1.5s infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.05); }
}

.current-player {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.player-indicator {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 15px;
  font-weight: bold;
  box-sizing: border-box;
  border: 2px solid transparent;
  min-width: 54px;
  text-align: center;
}

.player-indicator.black {
  background: #1a1a1a;
  color: white;
  border-color: #1a1a1a;
}

.player-indicator.white {
  background: #f8f9fa;
  color: #333;
  border-color: #ccc;
}

.board-wrapper {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
  background: #dcb35c;
  border-radius: 10px;
  box-shadow: 
    inset 0 0 20px rgba(0, 0, 0, 0.2),
    0 5px 15px rgba(0, 0, 0, 0.3);
}

.board {
  position: relative;
  background: #dcb35c;
}

.grid-lines {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
}

.horizontal-line {
  position: absolute;
  left: 0;
  width: 100%;
  height: 1px;
  background: #2c1810;
}

.vertical-line {
  position: absolute;
  top: 0;
  width: 1px;
  height: 100%;
  background: #2c1810;
}

.star-point {
  position: absolute;
  width: 8px;
  height: 8px;
  background: #2c1810;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  z-index: 1;
}

.click-area {
  position: relative;
}

.intersection {
  position: absolute;
  width: 40px;
  height: 40px;
  transform: translate(-50%, -50%);
  display: flex;
  justify-content: center;
  align-items: center;
  cursor: default;
  z-index: 2;
}

.intersection.can-click {
  cursor: pointer;
}

.intersection.can-click:hover::before {
  content: '';
  position: absolute;
  width: 30px;
  height: 30px;
  background: rgba(102, 126, 234, 0.3);
  border-radius: 50%;
}

.piece {
  position: relative;
  border-radius: 50%;
  z-index: 3;
  transition: transform 0.1s ease;
}

.piece.black {
  background: radial-gradient(circle at 30% 30%, #333, #000);
  box-shadow: 
    2px 2px 4px rgba(0, 0, 0, 0.5),
    inset -2px -2px 4px rgba(255, 255, 255, 0.1);
}

.piece.white {
  background: radial-gradient(circle at 30% 30%, #fff, #e6e6e6);
  box-shadow: 
    2px 2px 4px rgba(0, 0, 0, 0.3),
    inset -2px -2px 4px rgba(0, 0, 0, 0.1);
}

.piece:hover {
  transform: scale(1.05);
}

.game-controls {
  display: flex;
  gap: 20px;
  margin-top: 25px;
}

.btn {
  padding: 12px 30px;
  font-size: 1rem;
  font-weight: 600;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.btn-restart {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.btn-restart:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.6);
}

.btn-restart:active {
  transform: translateY(0);
}

.btn-undo {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  color: white;
  box-shadow: 0 4px 15px rgba(245, 87, 108, 0.4);
}

.btn-undo:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(245, 87, 108, 0.6);
}

.btn-undo:active:not(:disabled) {
  transform: translateY(0);
}

.btn-undo:disabled {
  background: #ccc;
  cursor: not-allowed;
  box-shadow: none;
}
</style>
