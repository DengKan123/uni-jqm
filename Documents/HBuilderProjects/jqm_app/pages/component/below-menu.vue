<template>
	<view class="tab-wrap">
		<!-- 0 首页 -->
		<view class="tab-item" @click="handleClick(0)">
			<view class="tab-icon" :class="{active: activeIndex === 0}">
				<image class="tab-img" src="/static/icon/tab-home.png" mode="aspectFit"></image>
			</view>
		</view>
		<!-- 1 社区 -->
		<view class="tab-item" @click="handleClick(1)">
			<view class="tab-icon" :class="{active: activeIndex === 1}">
				<image class="tab-img" src="/static/icon/tab-chat.png" mode="aspectFit"></image>
			</view>
		</view>
		<!-- 2 发布 中间大按钮 -->
		<view class="tab-item publish-item" @click="handleClick(2)">
			<view class="publish-icon">
				<image class="publish-img" src="/static/icon/fb.png" mode="aspectFit"></image>
			</view>
		</view>
		<!-- 3 商城 -->
		<view class="tab-item" @click="handleClick(3)">
			<view class="tab-icon" :class="{active: activeIndex === 3}">
				<image class="tab-img" src="/static/icon/tab-bag.png" mode="aspectFit"></image>
			</view>
		</view>
		<!-- 4 我的 -->
		<view class="tab-item" @click="handleClick(4)">
			<view class="tab-icon" :class="{active: activeIndex === 4}">
				<image class="tab-img" src="/static/icon/tab-video.png" mode="aspectFit"></image>
			</view>
		</view>
	</view>
</template>
<script>
	export default {
		name: "belowMenu",
		props: {
			current: {
				type: Number,
				default: 0
			}
		},
		computed: {
			activeIndex() {
				return this.current
			}
		},
		methods: {
			handleClick(idx) {
				this.$emit('change', idx)
			}
		}
	}
</script>
<style scoped>
	.tab-wrap {
		position: fixed;
		left: 30rpx;
		right: 30rpx;
		bottom: 40rpx;
		padding-bottom: env(safe-area-inset-bottom);
		height: 120rpx;
		background: #fff;
		border-radius: 999rpx;
		box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.08);
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 36rpx;
		/* 按钮之间统一间隔，和效果图匹配 */
		z-index: 999;
	}

	.tab-item {
		flex: 0 0 auto;
		/* 核心：取消自动拉伸均分 */
		display: flex;
		justify-content: center;
		align-items: center;
	}

	.tab-icon {
		width: 72rpx;
		height: 72rpx;
		border-radius: 24rpx;
		background-color: #eee;
		display: flex;
		align-items: center;
		justify-content: center;
		transition: all 0.24s;
	}

	.tab-icon.active {
		background-color: #000;
	}

	.tab-img {
		width: 40rpx;
		height: 40rpx;
	}

	/* 选中图标白色，未选中灰色 */
	.tab-icon.active .tab-img {
		filter: brightness(2);
	}

	.publish-item {
		flex: 0 0 auto;
	}

	.publish-icon {
		width: 104rpx;
		height: 104rpx;
		border-radius: 32rpx;
		background-color: #000;
		display: flex;
		align-items: center;
		justify-content: center;
		box-shadow: 0 8rpx 20rpx rgba(0, 0, 0, 0.15);
	}

	.publish-img {
		width: 50rpx;
		height: 50rpx;
	}
</style>
