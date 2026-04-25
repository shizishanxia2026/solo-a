<template>
  <div class="game-container">
    <div v-if="currentScreen === 'start'" class="screen start-screen">
      <h1 class="game-title">🏹 草原射靶 🏹</h1>
      <p class="game-subtitle">体验传统弓箭的魅力</p>
      <button @click="startGame" class="btn primary-btn">开始游戏</button>
    </div>

    <div v-else-if="currentScreen === 'character-select'" class="screen character-screen">
      <h2 class="screen-title">选择你的角色</h2>
      <div class="character-selection">
        <div 
          class="character-card" 
          :class="{ selected: selectedCharacter === 'male' }"
          @click="selectCharacter('male')"
        >
          <div class="character-avatar male">👨</div>
          <h3>男弓箭手</h3>
          <p>力量型角色，攻击力+5%</p>
        </div>
        <div 
          class="character-card" 
          :class="{ selected: selectedCharacter === 'female' }"
          @click="selectCharacter('female')"
        >
          <div class="character-avatar female">👩</div>
          <h3>女弓箭手</h3>
          <p>敏捷型角色，精准度+5%</p>
        </div>
      </div>
      <button @click="goToLevelSelect" class="btn primary-btn" :disabled="!selectedCharacter">
        确认选择
      </button>
    </div>

    <div v-else-if="currentScreen === 'level-select'" class="screen level-screen">
      <h2 class="screen-title">选择关卡</h2>
      <div class="level-grid">
        <div 
          v-for="level in levels" 
          :key="level.id"
          class="level-card"
          :class="{ locked: level.locked, current: currentLevel === level.id, completed: level.completed }"
          @click="selectLevel(level.id)"
        >
          <div class="level-number">
            {{ level.locked ? '🔒' : level.completed ? '✅' : level.id }}
          </div>
          <h3>{{ level.name }}</h3>
          <p>{{ level.description }}</p>
          <div class="level-stats">
            <span>目标: {{ level.targetScore }}分</span>
          </div>
        </div>
      </div>
      <div class="equipment-panel">
        <h3>当前装备</h3>
        <div class="equipment-display">
          <div class="current-bow">
            <span>🏹 {{ currentBow.name }}</span>
            <div class="bow-stats">
              <span>攻击力: {{ currentBow.attack }}</span>
              <span>精准度: {{ currentBow.accuracy }}%</span>
            </div>
          </div>
          <button @click="openEquipmentMenu" class="btn secondary-btn">切换装备</button>
        </div>
      </div>
      <button @click="startLevel" class="btn primary-btn" :disabled="!currentLevel || levels[currentLevel - 1].locked">
        开始关卡
      </button>
      <button @click="goToFreeMode" class="btn secondary-btn">自由射靶模式</button>
    </div>

    <div v-else-if="currentScreen === 'equipment'" class="screen equipment-screen">
      <h2 class="screen-title">武器装备</h2>
      <div class="equipment-list">
        <div 
          v-for="bow in availableBows" 
          :key="bow.id"
          class="equipment-card"
          :class="{ selected: currentBow.id === bow.id, locked: bow.locked }"
          @click="equipBow(bow)"
        >
          <div class="bow-icon">🏹</div>
          <h3>{{ bow.name }}</h3>
          <div class="bow-properties">
            <div class="property">
              <span class="label">攻击力:</span>
              <span class="value">{{ bow.attack }}</span>
            </div>
            <div class="property">
              <span class="label">精准度:</span>
              <span class="value">{{ bow.accuracy }}%</span>
            </div>
          </div>
          <p v-if="bow.locked" class="unlock-condition">解锁条件: {{ bow.unlockCondition }}</p>
          <p v-else-if="currentBow.id === bow.id" class="equipped-text">已装备</p>
        </div>
      </div>
      <button @click="goToLevelSelect" class="btn primary-btn">返回</button>
    </div>

    <div v-else-if="currentScreen === 'game' || currentScreen === 'free-mode'" class="screen game-screen">
      <div class="game-ui">
        <div class="game-stats">
          <div class="stat-item">
            <span class="stat-label">分数:</span>
            <span class="stat-value">{{ gameScore }}</span>
          </div>
          <div class="stat-item" v-if="currentScreen === 'game'">
            <span class="stat-label">目标:</span>
            <span class="stat-value">{{ levels[currentLevel - 1].targetScore }}分</span>
          </div>
          <div class="stat-item">
            <span class="stat-label">箭矢:</span>
            <span class="stat-value">{{ arrowsRemaining }}</span>
          </div>
          <div class="stat-item">
            <span class="stat-label">连击:</span>
            <span class="stat-value">{{ combo }}</span>
          </div>
        </div>
        <button @click="pauseGame" class="btn pause-btn">暂停</button>
      </div>
      <canvas ref="gameCanvas" @mousemove="handleMouseMove" @click="handleClick"></canvas>
    </div>

    <div v-if="showPauseMenu" class="modal-overlay">
      <div class="modal pause-modal">
        <h2>游戏暂停</h2>
        <div class="modal-buttons">
          <button @click="resumeGame" class="btn primary-btn">继续游戏</button>
          <button @click="exitGame" class="btn secondary-btn">退出游戏</button>
        </div>
      </div>
    </div>

    <div v-if="showQuiz" class="modal-overlay">
      <div class="modal quiz-modal">
        <h2>🎁 答题奖励</h2>
        <div class="question-container">
          <p class="question">{{ currentQuiz.question }}</p>
          <div class="options">
            <button 
              v-for="(option, index) in currentQuiz.options" 
              :key="index"
              @click="answerQuiz(index)"
              class="option-btn"
            >
              {{ option }}
            </button>
          </div>
        </div>
      </div>
    </div>

    <div v-if="showGiftBox" class="modal-overlay">
      <div class="modal gift-modal">
        <h2>🎁 恭喜你获得奖励!</h2>
        <div class="gift-content">
          <div class="gift-icon">{{ giftReward.type === 'arrow' ? '🏹' : giftReward.type === 'points' ? '💰' : '🎁' }}</div>
          <h3>{{ giftReward.name }}</h3>
          <p>{{ giftReward.description }}</p>
        </div>
        <button @click="collectGift" class="btn primary-btn">领取奖励</button>
      </div>
    </div>

    <div v-if="showGameOver" class="modal-overlay">
      <div class="modal gameover-modal">
        <h2>{{ gameWon ? '🎉 恭喜过关!' : '游戏结束' }}</h2>
        <div class="game-over-stats">
          <p>最终得分: {{ gameScore }}</p>
          <p v-if="gameWon">你已成功完成关卡!</p>
        </div>
        <div class="modal-buttons">
          <button @click="retryLevel" class="btn primary-btn">重新开始</button>
          <button @click="goToLevelSelect" class="btn secondary-btn">返回关卡选择</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted } from 'vue';

export default {
  name: 'App',
  setup() {
    const currentScreen = ref('start');
    const selectedCharacter = ref(null);
    const currentLevel = ref(null);
    const gameScore = ref(0);
    const arrowsRemaining = ref(10);
    const combo = ref(0);
    const showPauseMenu = ref(false);
    const showQuiz = ref(false);
    const showGiftBox = ref(false);
    const showGameOver = ref(false);
    const gameWon = ref(false);
    const gameCanvas = ref(null);
    let canvas = null;
    let ctx = null;
    let animationId = null;
    let mouseX = 0;
    let mouseY = 0;
    let targets = [];
    let arrows = [];
    let particles = [];
    let lastShotTime = 0;
    const gameMode = ref('campaign');

    const levels = ref([
      {
        id: 1,
        name: '新手训练',
        description: '基础射靶练习，熟悉操作',
        targetScore: 100,
        arrows: 15,
        locked: false,
        completed: false
      },
      {
        id: 2,
        name: '移动靶位',
        description: '靶心开始移动，考验反应',
        targetScore: 150,
        arrows: 12,
        locked: true,
        completed: false
      },
      {
        id: 3,
        name: '快速射击',
        description: '时间紧迫，快速瞄准',
        targetScore: 200,
        arrows: 10,
        locked: true,
        completed: false
      },
      {
        id: 4,
        name: '终极挑战',
        description: '综合考验，成为神射手',
        targetScore: 300,
        arrows: 8,
        locked: true,
        completed: false
      }
    ]);

    const availableBows = ref([
      {
        id: 1,
        name: '基础木弓',
        attack: 10,
        accuracy: 80,
        locked: false,
        unlockCondition: '初始装备'
      },
      {
        id: 2,
        name: '铁胎弓',
        attack: 15,
        accuracy: 85,
        locked: true,
        unlockCondition: '通过第1关'
      },
      {
        id: 3,
        name: '牛角弓',
        attack: 20,
        accuracy: 90,
        locked: true,
        unlockCondition: '通过第2关'
      },
      {
        id: 4,
        name: '神臂弓',
        attack: 25,
        accuracy: 95,
        locked: true,
        unlockCondition: '通过第3关'
      }
    ]);

    const currentBow = ref(availableBows.value[0]);

    const quizQuestions = [
      {
        question: '中国古代著名的神射手是谁？',
        options: ['后羿', '李广', '养由基', '黄忠'],
        answer: 2,
        reward: { type: 'arrows', value: 5, name: '额外箭矢 x5', description: '获得5支额外箭矢' }
      },
      {
        question: '弓箭的射程主要取决于什么？',
        options: ['弓的长度', '弓的材质', '弓的拉力', '箭的重量'],
        answer: 2,
        reward: { type: 'points', value: 50, name: '额外分数 +50', description: '获得50分额外分数' }
      },
      {
        question: '古代弓箭的主要用途不包括以下哪项？',
        options: ['狩猎', '战争', '祭祀', '运输'],
        answer: 3,
        reward: { type: 'bow', value: 2, name: '铁胎弓解锁', description: '提前解锁铁胎弓' }
      },
      {
        question: '箭术的最高境界被称为？',
        options: ['百步穿杨', '百发百中', '一箭双雕', '箭无虚发'],
        answer: 0,
        reward: { type: 'arrows', value: 10, name: '额外箭矢 x10', description: '获得10支额外箭矢' }
      }
    ];

    const currentQuiz = ref(quizQuestions[0]);
    const giftReward = ref(null);

    const startGame = () => {
      currentScreen.value = 'character-select';
    };

    const selectCharacter = (character) => {
      selectedCharacter.value = character;
    };

    const goToLevelSelect = () => {
      currentScreen.value = 'level-select';
      showPauseMenu.value = false;
      showGameOver.value = false;
    };

    const selectLevel = (levelId) => {
      if (!levels.value[levelId - 1].locked) {
        currentLevel.value = levelId;
      }
    };

    const startLevel = () => {
      if (currentLevel.value && !levels.value[currentLevel.value - 1].locked) {
        gameMode.value = 'campaign';
        currentScreen.value = 'game';
        initGame();
      }
    };

    const goToFreeMode = () => {
      gameMode.value = 'free';
      currentScreen.value = 'free-mode';
      initGame();
    };

    const openEquipmentMenu = () => {
      currentScreen.value = 'equipment';
    };

    const equipBow = (bow) => {
      if (!bow.locked) {
        currentBow.value = bow;
      }
    };

    const initGame = () => {
      gameScore.value = 0;
      combo.value = 0;
      showPauseMenu.value = false;
      showQuiz.value = false;
      showGiftBox.value = false;
      showGameOver.value = false;
      gameWon.value = false;
      
      if (gameMode.value === 'campaign') {
        arrowsRemaining.value = levels.value[currentLevel.value - 1].arrows;
      } else {
        arrowsRemaining.value = 999; // 自由模式无限箭矢
      }

      targets = [];
      arrows = [];
      particles = [];

      if (canvas) {
        createTargets();
        gameLoop();
      }
    };

    const createTargets = () => {
      const numTargets = gameMode.value === 'campaign' ? currentLevel.value + 2 : 5;
      for (let i = 0; i < numTargets; i++) {
        targets.push(createTarget());
      }
    };

    const createTarget = () => {
      const level = gameMode.value === 'campaign' ? currentLevel.value : 1;
      const size = 40 + Math.random() * 40;
      const x = 100 + Math.random() * (canvas.width - 200);
      const y = 100 + Math.random() * (canvas.height - 200);
      
      let vx = 0;
      let vy = 0;
      
      if (level >= 2 || gameMode.value === 'free') {
        vx = (Math.random() - 0.5) * (level + 1);
        vy = (Math.random() - 0.5) * (level + 1);
      }

      return {
        x,
        y,
        size,
        vx,
        vy,
        points: Math.floor(100 * (80 / size)) // 越小的靶分值越高
      };
    };

    const gameLoop = () => {
      if (!showPauseMenu.value && !showQuiz.value && !showGiftBox.value && !showGameOver.value) {
        update();
        render();
      }
      animationId = requestAnimationFrame(gameLoop);
    };

    const update = () => {
      // 更新靶心位置
      targets.forEach(target => {
        target.x += target.vx;
        target.y += target.vy;

        // 边界碰撞
        if (target.x - target.size < 0 || target.x + target.size > canvas.width) {
          target.vx *= -1;
        }
        if (target.y - target.size < 0 || target.y + target.size > canvas.height) {
          target.vy *= -1;
        }
      });

      // 更新箭矢
      arrows = arrows.filter(arrow => {
        arrow.x += arrow.vx;
        arrow.y += arrow.vy;
        arrow.rotation += arrow.vr;
        return arrow.x > -50 && arrow.x < canvas.width + 50 && arrow.y > -50 && arrow.y < canvas.height + 50;
      });

      // 更新粒子效果
      particles = particles.filter(particle => {
        particle.x += particle.vx;
        particle.y += particle.vy;
        particle.life -= 0.02;
        return particle.life > 0;
      });
    };

    const render = () => {
      // 清空画布
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      // 绘制草原背景
      drawGrasslandBackground();

      // 绘制靶心
      targets.forEach(target => drawTarget(target));

      // 绘制箭矢
      arrows.forEach(arrow => drawArrow(arrow));

      // 绘制瞄准线（如果有剩余箭矢）
      if (arrowsRemaining.value > 0) {
        drawAimLine();
      }

      // 绘制粒子效果
      particles.forEach(particle => drawParticle(particle));
    };

    const drawGrasslandBackground = () => {
      // 天空渐变
      const skyGradient = ctx.createLinearGradient(0, 0, 0, canvas.height * 0.6);
      skyGradient.addColorStop(0, '#87CEEB');
      skyGradient.addColorStop(1, '#E0F6FF');
      ctx.fillStyle = skyGradient;
      ctx.fillRect(0, 0, canvas.width, canvas.height * 0.6);

      // 草地渐变
      const grassGradient = ctx.createLinearGradient(0, canvas.height * 0.6, 0, canvas.height);
      grassGradient.addColorStop(0, '#98FB98');
      grassGradient.addColorStop(1, '#32CD32');
      ctx.fillStyle = grassGradient;
      ctx.fillRect(0, canvas.height * 0.6, canvas.width, canvas.height * 0.4);

      // 绘制云朵
      drawCloud(100, 80, 50);
      drawCloud(400, 120, 70);
      drawCloud(700, 90, 55);
      drawCloud(250, 60, 45);
      drawCloud(600, 140, 60);

      // 绘制远处的山丘
      ctx.fillStyle = '#228B22';
      ctx.beginPath();
      ctx.moveTo(0, canvas.height * 0.6);
      ctx.quadraticCurveTo(200, canvas.height * 0.45, 400, canvas.height * 0.55);
      ctx.quadraticCurveTo(600, canvas.height * 0.4, 800, canvas.height * 0.6);
      ctx.lineTo(canvas.width, canvas.height * 0.6);
      ctx.lineTo(0, canvas.height * 0.6);
      ctx.fill();
    };

    const drawCloud = (x, y, size) => {
      ctx.fillStyle = 'rgba(255, 255, 255, 0.8)';
      ctx.beginPath();
      ctx.arc(x, y, size, 0, Math.PI * 2);
      ctx.arc(x + size, y - size * 0.3, size * 0.8, 0, Math.PI * 2);
      ctx.arc(x + size * 2, y, size, 0, Math.PI * 2);
      ctx.arc(x + size, y + size * 0.2, size * 0.9, 0, Math.PI * 2);
      ctx.fill();
    };

    const drawTarget = (target) => {
      const { x, y, size } = target;

      // 靶心圆环
      const rings = [
        { radius: size, color: '#FFFFFF' },
        { radius: size * 0.8, color: '#000000' },
        { radius: size * 0.6, color: '#0000FF' },
        { radius: size * 0.4, color: '#FF0000' },
        { radius: size * 0.2, color: '#FFD700' }
      ];

      rings.forEach(ring => {
        ctx.fillStyle = ring.color;
        ctx.beginPath();
        ctx.arc(x, y, ring.radius, 0, Math.PI * 2);
        ctx.fill();
      });

      // 靶心中心
      ctx.fillStyle = '#FFD700';
      ctx.beginPath();
      ctx.arc(x, y, size * 0.1, 0, Math.PI * 2);
      ctx.fill();

      // 绘制分值
      ctx.fillStyle = '#000';
      ctx.font = '12px Arial';
      ctx.textAlign = 'center';
      ctx.fillText(`${target.points}分`, x, y + size + 20);
    };

    const drawArrow = (arrow) => {
      ctx.save();
      ctx.translate(arrow.x, arrow.y);
      ctx.rotate(arrow.rotation);

      // 箭杆
      ctx.strokeStyle = '#8B4513';
      ctx.lineWidth = 3;
      ctx.beginPath();
      ctx.moveTo(-25, 0);
      ctx.lineTo(25, 0);
      ctx.stroke();

      // 箭头
      ctx.fillStyle = '#C0C0C0';
      ctx.beginPath();
      ctx.moveTo(25, 0);
      ctx.lineTo(15, -5);
      ctx.lineTo(15, 5);
      ctx.closePath();
      ctx.fill();

      // 箭羽
      ctx.fillStyle = '#FF0000';
      ctx.beginPath();
      ctx.moveTo(-25, 0);
      ctx.lineTo(-30, -8);
      ctx.lineTo(-20, 0);
      ctx.closePath();
      ctx.fill();

      ctx.beginPath();
      ctx.moveTo(-25, 0);
      ctx.lineTo(-30, 8);
      ctx.lineTo(-20, 0);
      ctx.closePath();
      ctx.fill();

      ctx.restore();
    };

    const drawAimLine = () => {
      // 获取玩家位置（屏幕底部中心）
      const playerX = canvas.width / 2;
      const playerY = canvas.height - 50;

      // 计算角度
      const angle = Math.atan2(mouseY - playerY, mouseX - playerX);

      // 绘制瞄准线（虚线）
      ctx.strokeStyle = 'rgba(255, 0, 0, 0.5)';
      ctx.lineWidth = 2;
      ctx.setLineDash([10, 5]);
      ctx.beginPath();
      ctx.moveTo(playerX, playerY);
      
      // 计算瞄准线终点（沿着角度方向延伸一定长度）
      const lineLength = 500;
      const endX = playerX + Math.cos(angle) * lineLength;
      const endY = playerY + Math.sin(angle) * lineLength;
      
      ctx.lineTo(endX, endY);
      ctx.stroke();
      ctx.setLineDash([]);

      // 绘制瞄准点
      ctx.fillStyle = '#FF0000';
      ctx.beginPath();
      ctx.arc(mouseX, mouseY, 10, 0, Math.PI * 2);
      ctx.fill();
      ctx.strokeStyle = '#FFFFFF';
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.arc(mouseX, mouseY, 10, 0, Math.PI * 2);
      ctx.stroke();
    };

    const drawParticle = (particle) => {
      ctx.globalAlpha = particle.life;
      ctx.fillStyle = particle.color;
      ctx.beginPath();
      ctx.arc(particle.x, particle.y, particle.size, 0, Math.PI * 2);
      ctx.fill();
      ctx.globalAlpha = 1;
    };

    const handleMouseMove = (event) => {
      const rect = canvas.getBoundingClientRect();
      mouseX = event.clientX - rect.left;
      mouseY = event.clientY - rect.top;
    };

    const handleClick = (event) => {
      if (showPauseMenu.value || showQuiz.value || showGiftBox.value || showGameOver.value) {
        return;
      }

      if (arrowsRemaining.value <= 0) {
        return;
      }

      const now = Date.now();
      if (now - lastShotTime < 300) {
        return;
      }
      lastShotTime = now;

      shootArrow();
    };

    const shootArrow = () => {
      const playerX = canvas.width / 2;
      const playerY = canvas.height - 50;

      const angle = Math.atan2(mouseY - playerY, mouseX - playerX);
      const speed = 15 + currentBow.value.attack / 5; // 根据弓的攻击力调整速度

      const arrow = {
        x: playerX,
        y: playerY,
        vx: Math.cos(angle) * speed,
        vy: Math.sin(angle) * speed,
        rotation: angle,
        vr: 0.05
      };

      arrows.push(arrow);
      arrowsRemaining.value--;

      // 射击后立即检查碰撞（简化逻辑，实际应该在update中处理）
      setTimeout(() => checkCollisions(), 100);

      // 检查游戏结束条件
      if (gameMode.value === 'campaign' && arrowsRemaining.value <= 0) {
        setTimeout(() => {
          if (gameScore.value >= levels.value[currentLevel.value - 1].targetScore) {
            gameWon.value = true;
            completeLevel();
          }
          showGameOver.value = true;
        }, 1000);
      }
    };

    const checkCollisions = () => {
      arrows.forEach((arrow, arrowIndex) => {
        targets.forEach((target, targetIndex) => {
          const dx = arrow.x - target.x;
          const dy = arrow.y - target.y;
          const distance = Math.sqrt(dx * dx + dy * dy);

          if (distance < target.size) {
            // 命中！
            const hitScore = calculateHitScore(target, arrow);
            gameScore.value += hitScore;
            combo.value++;

            // 创建粒子效果
            createHitParticles(arrow.x, arrow.y);

            // 移除靶心并创建新的
            targets.splice(targetIndex, 1);
            targets.push(createTarget());

            // 随机触发答题奖励
            if (Math.random() < 0.3) { // 30%概率
              triggerQuiz();
            }

            // 检查是否通关
            if (gameMode.value === 'campaign' && gameScore.value >= levels.value[currentLevel.value - 1].targetScore) {
              setTimeout(() => {
                gameWon.value = true;
                completeLevel();
                showGameOver.value = true;
              }, 500);
            }
          }
        });
      });
    };

    const calculateHitScore = (target, arrow) => {
      let baseScore = target.points;
      
      // 精准度加成
      if (currentBow.value.accuracy > 80) {
        baseScore *= 1 + (currentBow.value.accuracy - 80) / 100;
      }

      // 连击加成
      if (combo.value > 1) {
        baseScore *= (1 + combo.value * 0.1);
      }

      return Math.floor(baseScore);
    };

    const createHitParticles = (x, y) => {
      const colors = ['#FF0000', '#FFA500', '#FFFF00', '#00FF00', '#00FFFF'];
      
      for (let i = 0; i < 20; i++) {
        const angle = (Math.PI * 2 * i) / 20;
        const speed = 2 + Math.random() * 3;
        
        particles.push({
          x,
          y,
          vx: Math.cos(angle) * speed,
          vy: Math.sin(angle) * speed,
          size: 2 + Math.random() * 3,
          color: colors[Math.floor(Math.random() * colors.length)],
          life: 1
        });
      }
    };

    const triggerQuiz = () => {
      showQuiz.value = true;
      const randomQuiz = quizQuestions[Math.floor(Math.random() * quizQuestions.length)];
      currentQuiz.value = randomQuiz;
    };

    const answerQuiz = (optionIndex) => {
      if (optionIndex === currentQuiz.value.answer) {
        // 答对了
        giftReward.value = currentQuiz.value.reward;
        
        // 应用奖励
        if (giftReward.value.type === 'arrows') {
          arrowsRemaining.value += giftReward.value.value;
        } else if (giftReward.value.type === 'points') {
          gameScore.value += giftReward.value.value;
        } else if (giftReward.value.type === 'bow') {
          const bow = availableBows.value.find(b => b.id === giftReward.value.value);
          if (bow) {
            bow.locked = false;
          }
        }

        showQuiz.value = false;
        showGiftBox.value = true;
      } else {
        // 答错了
        showQuiz.value = false;
      }
    };

    const collectGift = () => {
      showGiftBox.value = false;
    };

    const completeLevel = () => {
      if (currentLevel.value < levels.value.length) {
        levels.value[currentLevel.value - 1].completed = true;
        levels.value[currentLevel.value].locked = false;
        
        // 解锁新弓箭
        if (currentLevel.value < availableBows.value.length) {
          availableBows.value[currentLevel.value].locked = false;
        }
      } else {
        levels.value[currentLevel.value - 1].completed = true;
      }
    };

    const pauseGame = () => {
      showPauseMenu.value = true;
    };

    const resumeGame = () => {
      showPauseMenu.value = false;
    };

    const exitGame = () => {
      if (animationId) {
        cancelAnimationFrame(animationId);
      }
      showPauseMenu.value = false;
      goToLevelSelect();
    };

    const retryLevel = () => {
      showGameOver.value = false;
      if (gameMode.value === 'campaign') {
        startLevel();
      } else {
        goToFreeMode();
      }
    };

    onMounted(() => {
      canvas = gameCanvas.value;
      if (canvas) {
        ctx = canvas.getContext('2d');
        resizeCanvas();
        window.addEventListener('resize', resizeCanvas);
      }
    });

    const resizeCanvas = () => {
      if (canvas) {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
      }
    };

    onUnmounted(() => {
      if (animationId) {
        cancelAnimationFrame(animationId);
      }
      window.removeEventListener('resize', resizeCanvas);
    });

    return {
      currentScreen,
      selectedCharacter,
      currentLevel,
      gameScore,
      arrowsRemaining,
      combo,
      showPauseMenu,
      showQuiz,
      showGiftBox,
      showGameOver,
      gameWon,
      gameCanvas,
      levels,
      availableBows,
      currentBow,
      currentQuiz,
      giftReward,
      startGame,
      selectCharacter,
      goToLevelSelect,
      selectLevel,
      startLevel,
      goToFreeMode,
      openEquipmentMenu,
      equipBow,
      pauseGame,
      resumeGame,
      exitGame,
      retryLevel,
      handleMouseMove,
      handleClick,
      answerQuiz,
      collectGift
    };
  }
};
</script>

<style>
.game-container {
  width: 100%;
  min-height: 100vh;
  position: relative;
}

.screen {
  width: 100%;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.start-screen {
  background: linear-gradient(135deg, #87CEEB 0%, #98FB98 100%);
  text-align: center;
}

.game-title {
  font-size: 4rem;
  color: #2c3e50;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
  margin-bottom: 20px;
}

.game-subtitle {
  font-size: 1.5rem;
  color: #34495e;
  margin-bottom: 40px;
}

.btn {
  padding: 15px 40px;
  font-size: 1.2rem;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  font-weight: bold;
  margin: 10px;
}

.primary-btn {
  background: linear-gradient(45deg, #ff6b6b, #ee5a24);
  color: white;
  box-shadow: 0 4px 15px rgba(238, 90, 36, 0.4);
}

.primary-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(238, 90, 36, 0.6);
}

.primary-btn:disabled {
  background: #ccc;
  cursor: not-allowed;
  transform: none;
}

.secondary-btn {
  background: linear-gradient(45deg, #3498db, #2980b9);
  color: white;
  box-shadow: 0 4px 15px rgba(52, 152, 219, 0.4);
}

.secondary-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(52, 152, 219, 0.6);
}

.character-screen {
  background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
}

.screen-title {
  font-size: 2.5rem;
  color: #2c3e50;
  margin-bottom: 40px;
  text-align: center;
}

.character-selection {
  display: flex;
  gap: 50px;
  margin-bottom: 40px;
}

.character-card {
  background: white;
  border-radius: 20px;
  padding: 30px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
  width: 200px;
}

.character-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 15px 40px rgba(0,0,0,0.2);
}

.character-card.selected {
  border: 3px solid #ff6b6b;
  transform: translateY(-10px);
  box-shadow: 0 15px 40px rgba(255, 107, 107, 0.4);
}

.character-avatar {
  font-size: 5rem;
  margin-bottom: 20px;
}

.character-card h3 {
  font-size: 1.5rem;
  color: #2c3e50;
  margin-bottom: 10px;
}

.character-card p {
  color: #7f8c8d;
  font-size: 0.9rem;
}

.level-screen {
  background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
}

.level-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
  margin-bottom: 40px;
  max-width: 800px;
}

.level-card {
  background: white;
  border-radius: 15px;
  padding: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
}

.level-card:hover:not(.locked) {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0,0,0,0.15);
}

.level-card.locked {
  opacity: 0.6;
  cursor: not-allowed;
  background: #f0f0f0;
}

.level-card.current {
  border: 2px solid #ff6b6b;
}

.level-card.completed {
  background: linear-gradient(45deg, #d4edda, #c3e6cb);
}

.level-number {
  font-size: 3rem;
  margin-bottom: 10px;
  font-weight: bold;
  color: #2c3e50;
}

.level-card h3 {
  font-size: 1.3rem;
  color: #2c3e50;
  margin-bottom: 10px;
}

.level-card p {
  color: #7f8c8d;
  font-size: 0.9rem;
  margin-bottom: 10px;
}

.level-stats {
  font-size: 0.85rem;
  color: #3498db;
  font-weight: bold;
}

.equipment-panel {
  background: white;
  border-radius: 15px;
  padding: 20px;
  margin-bottom: 30px;
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
  width: 100%;
  max-width: 400px;
}

.equipment-panel h3 {
  color: #2c3e50;
  margin-bottom: 15px;
  text-align: center;
}

.equipment-display {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.current-bow {
  text-align: center;
}

.current-bow > span {
  font-size: 1.2rem;
  color: #2c3e50;
  font-weight: bold;
}

.bow-stats {
  display: flex;
  gap: 20px;
  margin-top: 10px;
}

.bow-stats span {
  color: #7f8c8d;
  font-size: 0.9rem;
}

.equipment-screen {
  background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
}

.equipment-list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
  margin-bottom: 40px;
  max-width: 800px;
}

.equipment-card {
  background: white;
  border-radius: 15px;
  padding: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
  text-align: center;
}

.equipment-card:hover:not(.locked) {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0,0,0,0.15);
}

.equipment-card.locked {
  opacity: 0.6;
  cursor: not-allowed;
  background: #f0f0f0;
}

.equipment-card.selected {
  border: 2px solid #ff6b6b;
}

.bow-icon {
  font-size: 4rem;
  margin-bottom: 15px;
}

.equipment-card h3 {
  font-size: 1.2rem;
  color: #2c3e50;
  margin-bottom: 15px;
}

.bow-properties {
  margin-bottom: 15px;
}

.property {
  display: flex;
  justify-content: space-between;
  margin-bottom: 8px;
}

.label {
  color: #7f8c8d;
}

.value {
  color: #2c3e50;
  font-weight: bold;
}

.unlock-condition {
  color: #e74c3c;
  font-size: 0.85rem;
}

.equipped-text {
  color: #27ae60;
  font-weight: bold;
}

.game-screen {
  position: relative;
  padding: 0;
  overflow: hidden;
}

.game-ui {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  z-index: 10;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 30px;
  background: rgba(0,0,0,0.3);
}

.game-stats {
  display: flex;
  gap: 30px;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-label {
  color: rgba(255,255,255,0.8);
  font-size: 0.9rem;
  margin-bottom: 5px;
}

.stat-value {
  color: white;
  font-size: 1.5rem;
  font-weight: bold;
}

.pause-btn {
  padding: 10px 20px;
  font-size: 1rem;
  background: rgba(255,255,255,0.2);
  color: white;
  border: 2px solid white;
  border-radius: 10px;
}

.pause-btn:hover {
  background: rgba(255,255,255,0.3);
}

canvas {
  display: block;
  cursor: crosshair;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0,0,0,0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
}

.modal {
  background: white;
  border-radius: 20px;
  padding: 40px;
  text-align: center;
  max-width: 500px;
  width: 90%;
  box-shadow: 0 20px 60px rgba(0,0,0,0.3);
}

.modal h2 {
  font-size: 2rem;
  color: #2c3e50;
  margin-bottom: 30px;
}

.modal-buttons {
  display: flex;
  gap: 20px;
  justify-content: center;
}

.quiz-modal .question-container {
  margin-bottom: 30px;
}

.question {
  font-size: 1.3rem;
  color: #2c3e50;
  margin-bottom: 25px;
  line-height: 1.5;
}

.options {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 15px;
}

.option-btn {
  padding: 15px 20px;
  font-size: 1.1rem;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.option-btn:hover {
  background: #2980b9;
  transform: translateY(-2px);
}

.gift-modal .gift-content {
  margin-bottom: 30px;
}

.gift-icon {
  font-size: 5rem;
  margin-bottom: 20px;
}

.gift-content h3 {
  font-size: 1.5rem;
  color: #2c3e50;
  margin-bottom: 10px;
}

.gift-content p {
  color: #7f8c8d;
  font-size: 1.1rem;
}

.gameover-modal .game-over-stats {
  margin-bottom: 30px;
}

.game-over-stats p {
  font-size: 1.3rem;
  color: #2c3e50;
  margin-bottom: 15px;
}

@media (max-width: 768px) {
  .game-title {
    font-size: 2.5rem;
  }

  .character-selection {
    flex-direction: column;
    gap: 30px;
  }

  .level-grid {
    grid-template-columns: 1fr;
  }

  .equipment-list {
    grid-template-columns: 1fr;
  }

  .game-stats {
    gap: 15px;
  }

  .stat-value {
    font-size: 1.2rem;
  }

  .options {
    grid-template-columns: 1fr;
  }
}
</style>
