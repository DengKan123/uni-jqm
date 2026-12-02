<template>
	<view class="page">
		<view class="status-bar-placeholder"></view>
		<view class="top-nav">
			<view class="nav-left">
				<text class="menu-icon">≡</text>
				<text class="title">RORO</text>
			</view>
			<view class="nav-right">
				<view class="icon-box">
					<text class="icon">🔔</text>
					<view class="red-dot"></view>
				</view>
				<view class="icon-box">
					<text class="icon">✉️</text>
				</view>
				<view class="avatar">
					<image src="/static/avatar.png" mode="aspectFill"></image>
				</view>
			</view>
		</view>
		<view class="device-row">
			<view class="device-left">
				<text class="clock">🕒</text>
				<text>腕表已连接 | 100%</text>
			</view>
			<view class="dot-group">
				<view class="dot red"></view>
				<view class="dot yellow"></view>
			</view>
		</view>
		<card-swiper :imgList="cardImgArr"></card-swiper>
		<view style="margin-top: 7vh;" class="call-btn" @click="startCall">
			<text class="btn-text">📞 和数字人通话</text>
		</view>
		<view class="float-group">
			<view class="float-btn mic">🎤</view>
			<view class="float-btn ai">🤖</view>
		</view>
		<custom-tabbar :current="globalTab" @change="onTabChange"></custom-tabbar>
	</view>
</template>
<script>
	import customTabbar from '@/pages/component/below-menu.vue'
	import cardSwiper from '@/pages/component/card-swiper.vue'
	export default {
		components: {
			cardSwiper,
			customTabbar
		},
		data() {
			return {
				globalTab: 0,
				cardImgArr: [{
						id: 1,
						src: "/static/card/card1.png"
					},
					{
						id: 2,
						src: "/static/card/card2.png"
					},
					{
						id: 3,
						src: "/static/card/card3.png"
					}
				]
			}
		},
		onShow() {
			this.globalTab = getApp().globalData.activeTab
		},
		methods: {
			onTabChange(index) {
				getApp().globalData.activeTab = index
				this.globalTab = index
				if (index === 0) {
					uni.pageScrollTo({
						scrollTop: 0
					})
				} else if (index === 1) {
					uni.switchTab({
						url: "/pages/community/community",
						success: () => console.log('跳转社区成功'),
						fail: (err) => console.error('跳转社区失败：', err)
					})
				} else if (index === 2) {
					console.log('点击发布')
				} else if (index === 3) {
					console.log('商城，暂未开发')
				} else if (index === 4) {
					console.log('我的，暂未开发')
				}
			},
			startCall() {
				console.log("开始数字人通话")
			}
		}
	}
</script>
<style scoped>
	.page {
		background-color: #f5f6f8;
		min-height: 100vh;
		padding-bottom: 180rpx;
	}

	.status-bar-placeholder {
		width: 100%;
		height: 60rpx;
	}

	.top-nav {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 10rpx 30rpx 12rpx;
	}

	.nav-left {
		display: flex;
		align-items: center;
		gap: 16rpx;
	}

	.menu-icon {
		font-size: 40rpx;
		font-weight: bold;
	}

	.title {
		font-size: 52rpx;
		font-weight: bold;
	}

	.nav-right {
		display: flex;
		align-items: center;
		gap: 24rpx;
	}

	.icon-box {
		position: relative;
		font-size: 36rpx;
	}

	.red-dot {
		position: absolute;
		top: -4rpx;
		right: -4rpx;
		width: 16rpx;
		height: 16rpx;
		background: #ff4d4f;
		border-radius: 50%;
	}

	.avatar {
		width: 64rpx;
		height: 64rpx;
		border-radius: 50%;
		overflow: hidden;
	}

	.avatar image {
		width: 100%;
		height: 100%;
	}

	.device-row {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 0 30rpx 24rpx;
		font-size: 26rpx;
		color: #666;
	}

	.device-left {
		display: flex;
		align-items: center;
		gap: 8rpx;
	}

	.dot-group {
		display: flex;
		gap: 12rpx;
	}

	.dot {
		width: 20rpx;
		height: 20rpx;
		border-radius: 50%;
	}

	.dot.red {
		background: #ff4d4f;
	}

	.dot.yellow {
		background: #ffc53d;
	}

	.call-btn {
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 12rpx;
		width: 460rpx;
		height: 76rpx;
		margin: 0 auto;
		background: #000000;
		color: #fff;
		border-radius: 999rpx;
		font-size: 28rpx;
	}

	.float-group {
		position: fixed;
		right: 30rpx;
		top: 420rpx;
		display: flex;
		flex-direction: column;
		gap: 20rpx;
		z-index: 99;
	}

	.float-btn {
		width: 72rpx;
		height: 72rpx;
		border-radius: 50%;
		background: #fff;
		box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.1);
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 32rpx;
	}

	.float-btn.ai {
		background: linear-gradient(135deg, #7b61ff, #4028c7);
		color: #fff;
	}
</style>
