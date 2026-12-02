<template>
	<view class="card-wrap" @click="handleWrapClick">
		<view class="card-container" @touchstart.stop="handleTouchStart" @touchmove.stop="handleTouchMove"
			@touchend.stop="handleTouchEnd">
			<view v-for="(item, idx) in showList" :key="item.id" class="card-item" :class="{
					'is-dragging': draggingId === item.id
				}" :style="getCardStyle(idx, item.id)" @click.stop="onCardClick(item)">
				<image class="card-img" :src="item.src" mode="aspectFill"></image>
			</view>
		</view>
		<view v-if="stashList.length > 0" class="stash-box" :class="{ 'stash-box-top': showList.length === 0 }"
			@click.stop="unfoldCards">
			<view class="stash-card-list">
				<view v-for="(item, idx) in stashList" :key="'stash_' + item.id" class="stash-card"
					:style="{ zIndex: idx }">
					<image class="stash-img" :src="item.src" mode="aspectFill"></image>
				</view>
			</view>
		</view>
	</view>
</template>
<script>
	export default {
		props: {
			imgList: {
				type: Array,
				default: () => []
			}
		},
		data() {
			return {
				showList: [],
				stashList: [],
				touchStartX: 0,
				touchStartY: 0,
				touchStartTime: 0,
				dragX: 0,
				dragY: 0,
				poppedId: null,
				isAnimating: false,
				draggingId: null,
				speedThreshold: 0.22,
				upYThreshold: -25,
				timer: null,
				baseScale: 1.08,
				jumpUrl: "/pages/web-human/web-human",
				isTabPage: false
			}
		},
		watch: {
			imgList: {
				handler(val) {
					this.initCards()
				},
				immediate: true
			}
		},
		mounted() {
			this.initCards()
			this.checkStartLoop()
		},
		beforeDestroy() {
			this.clearTimer()
		},
		methods: {
			handleWrapClick() {
				if (this.poppedId) {
					this.poppedId = null
					this.checkStartLoop()
				}
			},
			clearTimer() {
				if (this.timer) {
					clearInterval(this.timer)
					this.timer = null
				}
			},
			checkStartLoop() {
				this.clearTimer()
				// 只有等于3张才自动轮播
				if (this.showList.length === 3) {
					this.timer = setInterval(() => {
						if (!this.isAnimating && !this.poppedId) {
							this.autoNextCard()
						}
					}, 3000)
				}
			},
			initCards() {
				this.showList = JSON.parse(JSON.stringify(this.imgList))
				this.stashList = []
				this.dragX = 0
				this.dragY = 0
				this.poppedId = null
				this.draggingId = null
				this.isAnimating = false
				this.checkStartLoop()
			},
			onCardClick(item) {
				console.log('点击卡片 | isAnimating=', this.isAnimating, '数量=', this.showList.length)
				const len = this.showList.length
				if (len <= 3) {
					console.log("执行跳转 <=3")
					if (this.isTabPage) {
						uni.switchTab({
							url: this.jumpUrl,
							success: res => console.log("✅switchTab成功", res),
							fail: err => console.error("❌switchTab失败", err)
						})
					} else {
						uni.navigateTo({
							url: this.jumpUrl,
							success: res => console.log("✅navigateTo成功", res),
							fail: err => console.error("❌navigateTo失败", err)
						})
					}
				} else {
					if (this.poppedId === item.id) {
						console.log("大于3张，二次点击跳转")
						if (this.isTabPage) {
							uni.switchTab({
								url: this.jumpUrl
							})
						} else {
							uni.navigateTo({
								url: this.jumpUrl
							})
						}
					} else {
						console.log("弹出卡片")
						this.poppedId = item.id
						this.clearTimer()
					}
				}
			},
			getCardStyle(idx, id) {
				const len = this.showList.length
				const scale = this.baseScale
				// ========== 新增：只剩1张卡片分支，支持拖拽跟随 dragX dragY ==========
				if (len === 1) {
					const isPopped = this.poppedId === id
					const popOffset = isPopped ? 160 : 0
					return {
						transform: `translate(${this.dragX}rpx, ${this.dragY + 30}rpx) translateX(${popOffset}rpx) scale(${scale}) rotate(0deg)`,
						zIndex: 10,
						opacity: 1
					}
				}
				if (len === 2) {
					if (idx === 0) {
						const isPopped = this.poppedId === id
						const popOffset = isPopped ? 160 : 0
						return {
							transform: `translate(${this.dragX}rpx, ${this.dragY}rpx) translateX(${-140 + popOffset}rpx) translateY(0rpx) scale(${scale}) rotate(-5deg)`,
							zIndex: 10,
							opacity: 1
						}
					} else {
						const isPopped = this.poppedId === id
						const popOffset = isPopped ? 160 : 0
						return {
							transform: `translateX(${140 + popOffset}rpx) translateY(0rpx) scale(${scale}) rotate(5deg)`,
							zIndex: 9,
							opacity: 1
						}
					}
				}
				if (len === 3) {
					if (idx === 0) {
						const isPopped = this.poppedId === id
						const popOffset = isPopped ? 160 : 0
						return {
							transform: `translate(${this.dragX}rpx, ${this.dragY + 30}rpx) translateX(${popOffset}rpx) scale(${scale}) rotate(0deg)`,
							zIndex: 10,
							opacity: 1
						}
					} else if (idx === 1) {
						const isPopped = this.poppedId === id
						const popOffset = isPopped ? 160 : 0
						return {
							transform: `translateX(${-175 + popOffset}rpx) translateY(-35rpx) scale(${scale}) rotate(-5deg)`,
							zIndex: 9,
							opacity: 0.95
						}
					} else if (idx === 2) {
						const isPopped = this.poppedId === id
						const popOffset = isPopped ? 160 : 0
						return {
							transform: `translateX(${175 + popOffset}rpx) translateY(-55rpx) scale(${scale}) rotate(5deg)`,
							zIndex: 8,
							opacity: 0.95
						}
					}
				}
				if (len > 3) {
					if (idx === 0) {
						const isPopped = this.poppedId === id
						const popOffset = isPopped ? 160 : 0
						return {
							transform: `translate(${this.dragX}rpx, ${this.dragY + 30}rpx) translateX(${popOffset}rpx) scale(${scale}) rotate(0deg)`,
							zIndex: 10,
							opacity: 1
						}
					} else if (idx === 1) {
						const isPopped = this.poppedId === id
						const popOffset = isPopped ? 160 : 0
						return {
							transform: `translateX(${-175 + popOffset}rpx) translateY(-35rpx) scale(${scale}) rotate(-5deg)`,
							zIndex: 9,
							opacity: 0.95
						}
					} else if (idx === 2) {
						const isPopped = this.poppedId === id
						const popOffset = isPopped ? 160 : 0
						return {
							transform: `translateX(${175 + popOffset}rpx) translateY(-55rpx) scale(${scale}) rotate(5deg)`,
							zIndex: 8,
							opacity: 0.95
						}
					} else {
						return {
							transform: `translateX(220rpx) translateY(-70rpx) scale(${scale * 0.85}) rotate(6deg)`,
							zIndex: 7,
							opacity: 0.8
						}
					}
				}
				return {
					transform: `translateX(0rpx) translateY(30rpx) scale(${scale}) rotate(0deg)`,
					zIndex: 10
				}
			},
			autoNextCard() {
				if (this.showList.length < 2) return
				if (this.poppedId) {
					this.poppedId = null
					setTimeout(() => {
						this.doAutoSwitch()
					}, 320)
					return
				}
				this.doAutoSwitch()
			},
			doAutoSwitch() {
				this.isAnimating = true
				this.dragX = 380
				this.dragY = -60
				setTimeout(() => {
					const topCard = this.showList.shift()
					this.showList.push(topCard)
					this.dragX = 0
					this.dragY = 0
					this.isAnimating = false
					console.log("✅轮播动画结束，解锁点击")
				}, 350)
			},
			handleTouchStart(e) {
				if (this.isAnimating) return
				const t = e.touches[0]
				this.touchStartX = t.pageX
				this.touchStartY = t.pageY
				this.touchStartTime = Date.now()
				this.clearTimer()
				this.dragX = 0
				this.dragY = 0
				this.draggingId = this.showList[0]?.id ?? null
			},
			handleTouchMove(e) {
				if (this.isAnimating || !this.draggingId) return
				const t = e.touches[0]
				const moveDx = t.pageX - this.touchStartX
				this.dragX = moveDx
				this.dragY = t.pageY - this.touchStartY
			},
			handleTouchEnd() {
				if (this.isAnimating) return
				if (!this.draggingId) {
					this.resetDrag()
					return
				}
				const dx = this.dragX
				const dy = this.dragY
				const dt = Date.now() - this.touchStartTime
				if (dt <= 0) {
					this.resetDrag()
					return
				}
				const speed = Math.sqrt(dx * dx + dy * dy) / dt
				const isRightUp = dx > 40 && dy < this.upYThreshold
				if (speed > this.speedThreshold && isRightUp) {
					this.removeTopCardToStash()
				} else {
					this.resetDrag()
				}
			},
			resetDrag() {
				this.isAnimating = true
				this.dragX = 0
				this.dragY = 0
				setTimeout(() => {
					this.isAnimating = false
					this.draggingId = null
					this.checkStartLoop()
					console.log("✅拖拽复位完成，解锁点击")
				}, 300)
			},
			removeTopCardToStash() {
				this.isAnimating = true
				this.dragX = 400
				this.dragY = -400
				setTimeout(() => {
					const delCard = this.showList.shift()
					this.stashList.push(delCard)
					this.draggingId = null // 关键：清空拖拽标记，防止卡死
					this.checkStartLoop()
					this.resetDrag()
				}, 300)
			},
			unfoldCards() {
				this.isAnimating = true
				this.showList = [...this.stashList, ...this.showList]
				this.stashList = []
				setTimeout(() => {
					this.isAnimating = false
					this.draggingId = null
					this.checkStartLoop()
					console.log("✅收纳盒展开完成，解锁点击")
				}, 50)
			}
		}
	}
</script>
<style scoped>
	.card-wrap {
		width: 100%;
		height: 46vh;
		position: relative;
		box-sizing: border-box;
		margin-top: 5vh;
	}

	.card-container {
		width: 100%;
		height: 100%;
		position: absolute;
		left: 0;
		top: 0;
		z-index: 2;
		/* 卡片层级高于盒子，卡片压在盒子上面 */
		display: flex;
		align-items: center;
		justify-content: center;
		perspective: 1400rpx;
	}

	.card-item {
		width: 460rpx;
		height: 560rpx;
		border-radius: 32rpx;
		overflow: hidden;
		box-shadow: 0 10rpx 30rpx rgba(0, 0, 0, 0.14);
		position: absolute;
		transition: transform 320ms cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease-out, z-index 0.2s ease;
		transform-style: preserve-3d;
		will-change: transform;
	}

	/* 拖拽的时候关掉过渡动画，解决卡顿 */
	.card-item.is-dragging {
		transition: none !important;
	}

	.card-img {
		width: 100%;
		height: 100%;
	}

	.stash-box {
		position: absolute;
		bottom: 60rpx;
		left: 50%;
		transform: translateX(-50%);
		width: 520rpx;
		height: 160rpx;
		/* 淡紫渐变 + 高斯模糊，和截图一致 */
		background: rgba(224, 200, 235, 0.65);
		backdrop-filter: blur(12rpx);
		-webkit-backdrop-filter: blur(12rpx);
		border-radius: 999rpx;
		z-index: 1;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.stash-box.stash-box-top {
		z-index: 999;
	}

	.stash-card-list {
		display: flex;
		flex-direction: row;
	}

	.stash-card {
		width: 80rpx;
		height: 100rpx;
		margin: 0 4rpx;
		border-radius: 12rpx;
		overflow: hidden;
	}

	.stash-img {
		width: 100%;
		height: 100%;
	}
</style>
