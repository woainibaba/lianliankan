<template>
  <div id="app">
    <h1>连连看</h1>
    <div class="game-container">
      <div
        v-for="(row, i) in grid"
        :key="i"
        class="row"
      >
        <div
          v-for="(cell, j) in row"
          :key="j"
          :class="['cell', { selected: isSelected(i, j), matched: cell.matched, empty: !cell.value }]"
          @click="handleClick(i, j)"
        >
          {{ cell.value }}
        </div>
      </div>
    </div>
    <div v-if="gameOver" class="game-over">
      <h2>恭喜通关！</h2>
      <button @click="resetGame">再玩一次</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      grid: [],
      selectedCell: null,
      gameOver: false,
      symbols: ['🍎', '🍊', '🍋', '🍌', '🍍', '🥝', '🍇', '🍓'],
      rows: 8,
      cols: 8
    };
  },
  mounted() {
    this.initGame();
  },
  methods: {
    initGame() {
      const totalCells = this.rows * this.cols;
      const pairs = totalCells / 2;
      
      // 生成配对的符号
      let symbols = [];
      for (let i = 0; i < pairs; i++) {
        const symbol = this.symbols[i % this.symbols.length];
        symbols.push(symbol, symbol);
      }
      
      // 打乱符号
      symbols = symbols.sort(() => Math.random() - 0.5);
      
      // 创建网格（加一圈空白边框，方便边缘连接）
      this.grid = [];
      let index = 0;
      
      // 顶部边框
      this.grid.push(Array(this.cols + 2).fill(null).map(() => ({ value: '', matched: true })));
      
      for (let i = 0; i < this.rows; i++) {
        const row = [];
        // 左侧边框
        row.push({ value: '', matched: true });
        for (let j = 0; j < this.cols; j++) {
          row.push({
            value: symbols[index],
            matched: false
          });
          index++;
        }
        // 右侧边框
        row.push({ value: '', matched: true });
        this.grid.push(row);
      }
      
      // 底部边框
      this.grid.push(Array(this.cols + 2).fill(null).map(() => ({ value: '', matched: true })));
      
      this.selectedCell = null;
      this.gameOver = false;
    },
    isSelected(i, j) {
      return this.selectedCell && this.selectedCell.i === i && this.selectedCell.j === j;
    },
    handleClick(i, j) {
      const cell = this.grid[i][j];
      if (!cell.value || cell.matched) return;
      
      if (!this.selectedCell) {
        this.selectedCell = { i, j };
      } else {
        if (this.selectedCell.i === i && this.selectedCell.j === j) {
          this.selectedCell = null;
          return;
        }
        
        const firstCell = this.grid[this.selectedCell.i][this.selectedCell.j];
        if (firstCell.value === cell.value && this.canConnect(this.selectedCell.i, this.selectedCell.j, i, j)) {
          firstCell.matched = true;
          cell.matched = true;
          this.checkGameOver();
        }
        this.selectedCell = null;
      }
    },
    isEmpty(i, j) {
      return !this.grid[i][j].value || this.grid[i][j].matched;
    },
    canConnect(x1, y1, x2, y2) {
      if (x1 === x2 && y1 === y2) return false;
      if (this.grid[x1][y1].value !== this.grid[x2][y2].value) return false;
      
      // 方式1：直接相连（直线）
      if (this.lineConnect(x1, y1, x2, y2)) return true;
      
      // 方式2：单折连接（一个拐点）
      if (this.oneCornerConnect(x1, y1, x2, y2)) return true;
      
      // 方式3：双折连接（两个拐点）
      if (this.twoCornerConnect(x1, y1, x2, y2)) return true;
      
      return false;
    },
    lineConnect(x1, y1, x2, y2) {
      // 同一行
      if (x1 === x2) {
        const minY = Math.min(y1, y2);
        const maxY = Math.max(y1, y2);
        for (let y = minY + 1; y < maxY; y++) {
          if (!this.isEmpty(x1, y)) return false;
        }
        return true;
      }
      
      // 同一列
      if (y1 === y2) {
        const minX = Math.min(x1, x2);
        const maxX = Math.max(x1, x2);
        for (let x = minX + 1; x < maxX; x++) {
          if (!this.isEmpty(x, y1)) return false;
        }
        return true;
      }
      
      return false;
    },
    oneCornerConnect(x1, y1, x2, y2) {
      // 拐点1：(x1, y2)
      if (this.isEmpty(x1, y2) && this.lineConnect(x1, y1, x1, y2) && this.lineConnect(x1, y2, x2, y2)) {
        return true;
      }
      
      // 拐点2：(x2, y1)
      if (this.isEmpty(x2, y1) && this.lineConnect(x1, y1, x2, y1) && this.lineConnect(x2, y1, x2, y2)) {
        return true;
      }
      
      return false;
    },
    twoCornerConnect(x1, y1, x2, y2) {
      // 遍历所有可能的中间点
      for (let i = 0; i < this.grid.length; i++) {
        for (let j = 0; j < this.grid[0].length; j++) {
          if ((i === x1 && j === y1) || (i === x2 && j === y2)) continue;
          if (!this.isEmpty(i, j)) continue;
          
          // 检查 x1,y1 -> i,j -> x2,y2 是否可行
          if (this.oneCornerConnect(x1, y1, i, j) && this.oneCornerConnect(i, j, x2, y2)) {
            return true;
          }
        }
      }
      
      return false;
    },
    checkGameOver() {
      for (let i = 1; i <= this.rows; i++) {
        for (let j = 1; j <= this.cols; j++) {
          if (!this.grid[i][j].matched) {
            return;
          }
        }
      }
      this.gameOver = true;
    },
    resetGame() {
      this.initGame();
    }
  }
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
.game-container {
  display: inline-block;
  margin-top: 20px;
}
.row {
  display: flex;
}
.cell {
  width: 60px;
  height: 60px;
  border: 1px solid #ccc;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 30px;
  cursor: pointer;
  user-select: none;
}
.cell:hover:not(.empty):not(.matched) {
  background-color: #f0f0f0;
}
.selected {
  background-color: #42b983 !important;
}
.matched {
  opacity: 0;
  pointer-events: none;
}
.empty {
  opacity: 0;
  pointer-events: none;
}
.game-over {
  margin-top: 20px;
}
button {
  padding: 10px 20px;
  font-size: 16px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}
</style>
