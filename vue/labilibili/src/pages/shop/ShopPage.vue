<!--会员购页面-->
<template>
    <div class="shop-page">
        <!--返回顶部按钮-->
        <div id="back-top-btn-id" class="back-top-btn detail-btn-chosen common-btn-center based-box"
            @click="scrollToTop()">返回顶部</div>

        <!--搜索栏-->
        <SearchPanel class="search-box flex-based-container" />

        <!--轮播图区域-->
        <div class="carousel-section common-box">
            <div class="carousel-container">
                <div class="carousel-track" :style="{ transform: `translateX(-${currentSlide * 100}%)` }">
                    <div v-for="(item, index) in carouselData" :key="index" class="carousel-item"
                        @click="clickCarousel(item)">
                        <img :src="item.cover" :alt="item.title" class="carousel-img" />
                        <div class="carousel-overlay">
                            <div class="carousel-title">{{ item.title }}</div>
                            <div class="carousel-desc">{{ item.desc }}</div>
                            <div class="carousel-price">{{ item.price }}</div>
                        </div>
                    </div>
                </div>
                <div class="carousel-dots">
                    <span v-for="(item, index) in carouselData" :key="index" class="carousel-dot"
                        :class="{ 'dot-active': currentSlide === index }" @click="currentSlide = index">
                    </span>
                </div>
                <div class="carousel-arrow carousel-prev" @click="prevSlide">
                    <el-icon><ChevronLeft /></el-icon>
                </div>
                <div class="carousel-arrow carousel-next" @click="nextSlide">
                    <el-icon><ChevronRight /></el-icon>
                </div>
            </div>
        </div>

        <!--分类导航-->
        <div class="category-section common-box">
            <div class="category-grid">
                <div v-for="(cat, index) in categories" :key="index" class="category-item"
                    @click="clickCategory(cat)">
                    <div class="category-icon">
                        <el-icon :size="28">{{ cat.icon }}</el-icon>
                    </div>
                    <div class="category-name">{{ cat.name }}</div>
                </div>
            </div>
        </div>

        <!--限时抢购-->
        <div class="flash-sale-section common-box">
            <div class="section-header">
                <span class="section-title">
                    <el-icon><Timer /></el-icon>
                    限时抢购
                </span>
                <div class="countdown">
                    <span class="countdown-label">距结束</span>
                    <span class="countdown-num">{{ hours }}</span>
                    <span class="countdown-colon">:</span>
                    <span class="countdown-num">{{ minutes }}</span>
                    <span class="countdown-colon">:</span>
                    <span class="countdown-num">{{ seconds }}</span>
                </div>
                <span class="section-more">查看更多 ></span>
            </div>
            <div class="flash-sale-list">
                <div v-for="(item, index) in flashSaleList" :key="index" class="flash-sale-item"
                    @click="clickProduct(item)">
                    <div class="sale-cover">
                        <img :src="item.cover" :alt="item.title" />
                        <div class="sale-tag" v-if="item.discount">{{ item.discount }}折</div>
                    </div>
                    <div class="sale-info">
                        <div class="sale-title">{{ item.title }}</div>
                        <div class="sale-price">
                            <span class="current-price">¥{{ item.currentPrice }}</span>
                            <span class="original-price">¥{{ item.originalPrice }}</span>
                        </div>
                        <div class="sale-progress">
                            <div class="progress-bar">
                                <div class="progress-fill" :style="{ width: item.progress + '%' }"></div>
                            </div>
                            <span class="progress-text">已抢{{ item.progress }}%</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!--热门推荐-->
        <div class="hot-section common-box">
            <div class="section-header">
                <span class="section-title">
                    <el-icon><Fire /></el-icon>
                    热门推荐
                </span>
                <span class="section-more">更多好物 ></span>
            </div>
            <div class="product-grid">
                <div v-for="(item, index) in hotProductList" :key="index" class="product-card"
                    @click="clickProduct(item)">
                    <div class="product-cover">
                        <img :src="item.cover" :alt="item.title" class="cover-img" />
                        <div class="product-tags">
                            <span v-if="item.isNew" class="tag-new">新品</span>
                            <span v-if="item.isHot" class="tag-hot">热卖</span>
                        </div>
                        <div class="product-hover">
                            <el-button type="primary" size="small" class="quick-buy-btn">
                                立即购买
                            </el-button>
                        </div>
                    </div>
                    <div class="product-info">
                        <div class="product-title">{{ item.title }}</div>
                        <div class="product-desc">{{ item.desc }}</div>
                        <div class="product-price-row">
                            <div class="product-price">
                                <span class="price-symbol">¥</span>
                                <span class="price-value">{{ item.currentPrice }}</span>
                                <span class="price-original" v-if="item.originalPrice > item.currentPrice">
                                    ¥{{ item.originalPrice }}
                                </span>
                            </div>
                            <div class="product-sales">
                                已售{{ item.sales }}件
                            </div>
                        </div>
                        <div class="product-shop">
                            <img :src="item.shopAvatar" :alt="item.shopName" class="shop-avatar" />
                            <span class="shop-name">{{ item.shopName }}</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!--手办专区-->
        <div class="figure-section common-box">
            <div class="section-header">
                <span class="section-title">
                    <el-icon><Star /></el-icon>
                    手办专区
                </span>
                <div class="section-tabs">
                    <span class="tab-item" :class="{ 'tab-active': currentFigureTab === 'all' }"
                        @click="currentFigureTab = 'all'">全部</span>
                    <span class="tab-item" :class="{ 'tab-active': currentFigureTab === 'new' }"
                        @click="currentFigureTab = 'new'">新品</span>
                    <span class="tab-item" :class="{ 'tab-active': currentFigureTab === 'discount' }"
                        @click="currentFigureTab = 'discount'">特惠</span>
                </div>
            </div>
            <div class="product-grid">
                <div v-for="(item, index) in figureProductList" :key="index" class="product-card"
                    @click="clickProduct(item)">
                    <div class="product-cover">
                        <img :src="item.cover" :alt="item.title" class="cover-img" />
                        <div class="product-tags">
                            <span v-if="item.isNew" class="tag-new">新品</span>
                            <span v-if="item.isHot" class="tag-hot">热卖</span>
                        </div>
                    </div>
                    <div class="product-info">
                        <div class="product-title">{{ item.title }}</div>
                        <div class="product-price-row">
                            <div class="product-price">
                                <span class="price-symbol">¥</span>
                                <span class="price-value">{{ item.currentPrice }}</span>
                                <span class="price-original" v-if="item.originalPrice > item.currentPrice">
                                    ¥{{ item.originalPrice }}
                                </span>
                            </div>
                            <div class="product-sales">
                                已售{{ item.sales }}件
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!--周边专区-->
        <div class="periphery-section common-box">
            <div class="section-header">
                <span class="section-title">
                    <el-icon><Goods /></el-icon>
                    周边好物
                </span>
                <span class="section-more">查看更多 ></span>
            </div>
            <div class="product-grid">
                <div v-for="(item, index) in peripheryProductList" :key="index" class="product-card"
                    @click="clickProduct(item)">
                    <div class="product-cover">
                        <img :src="item.cover" :alt="item.title" class="cover-img" />
                    </div>
                    <div class="product-info">
                        <div class="product-title">{{ item.title }}</div>
                        <div class="product-price-row">
                            <div class="product-price">
                                <span class="price-symbol">¥</span>
                                <span class="price-value">{{ item.currentPrice }}</span>
                            </div>
                            <div class="product-sales">
                                已售{{ item.sales }}件
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!--固定底部信息栏-->
        <div class="footer-section common-box">
            <div class="footer-content">
                <div class="footer-title">会员购 - AIGCBILIBILI</div>
                <div class="footer-info">
                    <p>官方正品 · 限时特惠 · 售后无忧</p>
                    <p>客服热线：400-123-4567</p>
                    <p>工作时间：9:00 - 21:00</p>
                </div>
                <div class="footer-copyright">
                    <p>© 2024 AIGCBILIBILI 版权所有</p>
                </div>
            </div>
        </div>

        <!--购物车悬浮按钮-->
        <div class="cart-float" @click="showCart = !showCart">
            <el-icon :size="24"><ShoppingCart /></el-icon>
            <div class="cart-badge" v-if="cartCount > 0">{{ cartCount }}</div>
        </div>

        <!--购物车侧边栏-->
        <div class="cart-sidebar" :class="{ 'cart-open': showCart }">
            <div class="cart-header">
                <span class="cart-title">购物车</span>
                <span class="cart-clear" @click.stop="clearCart">清空</span>
                <el-icon class="cart-close" @click="showCart = false"><Close /></el-icon>
            </div>
            <div class="cart-empty" v-if="cartList.length === 0">
                <el-icon :size="48"><ShoppingCart /></el-icon>
                <p>购物车是空的</p>
            </div>
            <div class="cart-list" v-else>
                <div v-for="(item, index) in cartList" :key="index" class="cart-item">
                    <img :src="item.cover" :alt="item.title" class="cart-item-cover" />
                    <div class="cart-item-info">
                        <div class="cart-item-title">{{ item.title }}</div>
                        <div class="cart-item-price">¥{{ item.currentPrice }}</div>
                        <div class="cart-item-count">
                            <el-button size="small" @click.stop="changeCount(item, -1)">-</el-button>
                            <span class="count-num">{{ item.count }}</span>
                            <el-button size="small" @click.stop="changeCount(item, 1)">+</el-button>
                        </div>
                    </div>
                    <el-icon class="cart-item-remove" @click.stop="removeFromCart(index)"><Delete /></el-icon>
                </div>
            </div>
            <div class="cart-footer" v-if="cartList.length > 0">
                <div class="cart-total">
                    <span class="total-label">合计：</span>
                    <span class="total-price">¥{{ totalPrice }}</span>
                </div>
                <el-button type="primary" class="checkout-btn" @click="checkout">
                    去结算 ({{ cartCount }})
                </el-button>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import {
    ChevronLeft,
    ChevronRight,
    Timer,
    Fire,
    Star,
    Goods,
    ShoppingCart,
    Close,
    Delete,
    Monitor,
    VideoCamera,
    Headset,
    Box,
    Promotion,
    Coin,
    OfficeBuilding
} from '@element-plus/icons-vue'
import SearchPanel from '@/components/search/SearchPanel.vue'

const router = useRouter()

const currentSlide = ref(0)
const currentFigureTab = ref('all')
const showCart = ref(false)

const hours = ref('02')
const minutes = ref('30')
const seconds = ref('45')

let countdownTimer = null
let carouselTimer = null

const carouselData = [
    {
        id: 1,
        title: '原神周边大促销',
        desc: '精选手办、立牌、徽章限时5折起',
        cover: require('@/assets/img/cover.jpeg'),
        price: '¥99起'
    },
    {
        id: 2,
        title: '二次元好物节',
        desc: '动漫周边、游戏周边、手办模型',
        cover: require('@/assets/img/cover.jpeg'),
        price: '¥49起'
    },
    {
        id: 3,
        title: '新品首发',
        desc: '限定手办、独家周边抢先购',
        cover: require('@/assets/img/cover.jpeg'),
        price: '¥199起'
    }
]

const categories = [
    { name: '手办', icon: Star },
    { name: '周边', icon: Goods },
    { name: '数码', icon: Monitor },
    { name: '服饰', icon: Promotion },
    { name: '文具', icon: OfficeBuilding },
    { name: '图书', icon: Box },
    { name: '游戏', icon: VideoCamera },
    { name: '更多', icon: Coin }
]

const flashSaleList = [
    {
        id: 1,
        title: '原神 钟离 1/7 比例手办',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 699,
        originalPrice: 1299,
        discount: 5.4,
        progress: 78
    },
    {
        id: 2,
        title: '崩坏：星穹铁道 景元 手办',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 599,
        originalPrice: 999,
        discount: 6,
        progress: 65
    },
    {
        id: 3,
        title: '初音未来 10周年纪念版手办',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 899,
        originalPrice: 1599,
        discount: 5.6,
        progress: 85
    },
    {
        id: 4,
        title: '鬼灭之刃 祢豆子 Q版手办',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 199,
        originalPrice: 399,
        discount: 5,
        progress: 92
    }
]

const hotProductList = [
    {
        id: 1,
        title: '原神 枫丹系列 角色立牌套装',
        desc: '官方正版授权，高清印刷，亚克力材质',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 129,
        originalPrice: 199,
        sales: 2345,
        isNew: true,
        isHot: true,
        shopName: '原神官方旗舰店',
        shopAvatar: require('@/assets/img/avater.png')
    },
    {
        id: 2,
        title: '崩坏：星穹铁道 角色徽章 盲盒',
        desc: '随机款式，收藏必备，精美徽章',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 59,
        originalPrice: 79,
        sales: 5678,
        isNew: false,
        isHot: true,
        shopName: '米哈游周边店',
        shopAvatar: require('@/assets/img/avater.png')
    },
    {
        id: 3,
        title: '初音未来 限定版蓝牙耳机',
        desc: '联名款，主动降噪，40小时续航',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 399,
        originalPrice: 599,
        sales: 1234,
        isNew: true,
        isHot: false,
        shopName: '初音未来官方店',
        shopAvatar: require('@/assets/img/avater.png')
    },
    {
        id: 4,
        title: '鬼灭之刃 主题T恤 炭治郎款',
        desc: '纯棉材质，舒适透气，印花精美',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 89,
        originalPrice: 129,
        sales: 8956,
        isNew: false,
        isHot: true,
        shopName: '二次元服饰店',
        shopAvatar: require('@/assets/img/avater.png')
    },
    {
        id: 5,
        title: '原神 钟离 主题机械键盘',
        desc: '青轴/红轴可选，RGB背光，定制键帽',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 599,
        originalPrice: 899,
        sales: 678,
        isNew: true,
        isHot: true,
        shopName: '数码周边专卖店',
        shopAvatar: require('@/assets/img/avater.png')
    },
    {
        id: 6,
        title: '崩坏学园2 角色抱枕 八重樱款',
        desc: '双面印花，柔软舒适，PP棉填充',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 159,
        originalPrice: 229,
        sales: 3456,
        isNew: false,
        isHot: true,
        shopName: '抱枕专卖店',
        shopAvatar: require('@/assets/img/avater.png')
    }
]

const figureProductList = [
    {
        id: 1,
        title: '原神 雷电将军 1/7 手办',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 899,
        originalPrice: 1299,
        sales: 1234,
        isNew: true,
        isHot: true
    },
    {
        id: 2,
        title: '崩坏3 琪亚娜 空之律者手办',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 799,
        originalPrice: 1199,
        sales: 876,
        isNew: false,
        isHot: true
    },
    {
        id: 3,
        title: '初音未来 樱花版 手办',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 599,
        originalPrice: 799,
        sales: 2345,
        isNew: true,
        isHot: false
    },
    {
        id: 4,
        title: '鬼灭之刃 我妻善逸 手办',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 459,
        originalPrice: 599,
        sales: 1567,
        isNew: false,
        isHot: true
    }
]

const peripheryProductList = [
    {
        id: 1,
        title: '原神 钥匙扣 角色系列',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 29.9,
        sales: 5678
    },
    {
        id: 2,
        title: '崩坏：星穹铁道 鼠标垫',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 49.9,
        sales: 3456
    },
    {
        id: 3,
        title: '初音未来 马克杯',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 39.9,
        sales: 2345
    },
    {
        id: 4,
        title: '鬼灭之刃 笔记本',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 25.9,
        sales: 1876
    }
]

const cartList = ref([
    {
        id: 1,
        title: '原神 枫丹系列 角色立牌套装',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 129,
        count: 1
    },
    {
        id: 2,
        title: '崩坏：星穹铁道 角色徽章 盲盒',
        cover: require('@/assets/img/cover.jpeg'),
        currentPrice: 59,
        count: 2
    }
])

const cartCount = computed(() => {
    return cartList.value.reduce((total, item) => total + item.count, 0)
})

const totalPrice = computed(() => {
    return cartList.value.reduce((total, item) => total + item.currentPrice * item.count, 0).toFixed(2)
})

const startCountdown = () => {
    countdownTimer = setInterval(() => {
        let sec = parseInt(seconds.value)
        let min = parseInt(minutes.value)
        let hr = parseInt(hours.value)
        
        sec--
        if (sec < 0) {
            sec = 59
            min--
            if (min < 0) {
                min = 59
                hr--
                if (hr < 0) {
                    hr = 23
                }
            }
        }
        
        seconds.value = sec.toString().padStart(2, '0')
        minutes.value = min.toString().padStart(2, '0')
        hours.value = hr.toString().padStart(2, '0')
    }, 1000)
}

const startCarousel = () => {
    carouselTimer = setInterval(() => {
        nextSlide()
    }, 4000)
}

const prevSlide = () => {
    currentSlide.value = (currentSlide.value - 1 + carouselData.length) % carouselData.length
}

const nextSlide = () => {
    currentSlide.value = (currentSlide.value + 1) % carouselData.length
}

const clickCarousel = (item) => {
    ElMessage.info(`点击了轮播图：${item.title}`)
}

const clickCategory = (cat) => {
    ElMessage.info(`点击了分类：${cat.name}`)
}

const clickProduct = (item) => {
    ElMessage.info(`点击了商品：${item.title}`)
}

const addToCart = (item) => {
    const existItem = cartList.value.find(i => i.id === item.id)
    if (existItem) {
        existItem.count++
    } else {
        cartList.value.push({
            ...item,
            count: 1
        })
    }
    ElMessage.success('已加入购物车')
}

const removeFromCart = (index) => {
    cartList.value.splice(index, 1)
    ElMessage.info('已从购物车移除')
}

const clearCart = () => {
    cartList.value = []
    ElMessage.info('购物车已清空')
}

const changeCount = (item, delta) => {
    item.count += delta
    if (item.count <= 0) {
        const index = cartList.value.indexOf(item)
        if (index > -1) {
            cartList.value.splice(index, 1)
        }
    }
}

const checkout = () => {
    ElMessage.success(`结算成功，共 ${cartCount.value} 件商品，合计 ¥${totalPrice}`)
    cartList.value = []
    showCart.value = false
}

const scrollToTop = () => {
    window.scrollTo({
        top: 0,
        behavior: 'smooth'
    })
}

const scrollToTopByBtn = (elemDom) => {
    if (elemDom) {
        if (window.pageYOffset > 100 || window.scrollY > 100 || document.documentElement.scrollTop > 100) {
            elemDom.style.display = 'flex'
        } else {
            elemDom.style.display = 'none'
        }
    }
}

onMounted(() => {
    const scrollToTopButton = document.getElementById('back-top-btn-id')
    window.addEventListener('scroll', () => scrollToTopByBtn(scrollToTopButton))
    
    startCountdown()
    startCarousel()
})

onBeforeUnmount(() => {
    const scrollToTopButton = document.getElementById('back-top-btn-id')
    window.removeEventListener('scroll', () => scrollToTopByBtn(scrollToTopButton))
    
    if (countdownTimer) {
        clearInterval(countdownTimer)
    }
    if (carouselTimer) {
        clearInterval(carouselTimer)
    }
})
</script>

<style lang="scss" scoped>
.shop-page {
    display: flex;
    flex-direction: column;
    padding: 0 1rem;
    position: relative;
}

.back-top-btn {
    position: fixed;
    display: none;
    color: #6392c3;
    font-size: 1.2rem;
    font-weight: 600;
    width: 7rem;
    height: 3rem;
    top: 12rem;
    right: 3rem;
    z-index: 99;
}

.search-box {
    min-width: 33rem;
    height: 6rem;
    z-index: 5;
}

.common-box {
    margin: 1rem;
    padding: 1rem;
    background: #fff;
    border-radius: 10px;
    box-shadow: 0 2px 12px rgba(0, 0, 0, 0.1);
}

/* 轮播图 */
.carousel-section {
    padding: 0;
    overflow: hidden;
    
    .carousel-container {
        position: relative;
        width: 100%;
        height: 280px;
        
        .carousel-track {
            display: flex;
            height: 100%;
            transition: transform 0.5s ease;
        }
        
        .carousel-item {
            min-width: 100%;
            height: 100%;
            position: relative;
            cursor: pointer;
            
            .carousel-img {
                width: 100%;
                height: 100%;
                object-fit: cover;
            }
            
            .carousel-overlay {
                position: absolute;
                bottom: 0;
                left: 0;
                right: 0;
                padding: 2rem;
                background: linear-gradient(transparent, rgba(0, 0, 0, 0.7));
                color: #fff;
                
                .carousel-title {
                    font-size: 1.5rem;
                    font-weight: 700;
                    margin-bottom: 0.5rem;
                }
                
                .carousel-desc {
                    font-size: 1rem;
                    margin-bottom: 0.5rem;
                    opacity: 0.9;
                }
                
                .carousel-price {
                    font-size: 1.3rem;
                    font-weight: 700;
                    color: #ff6b6b;
                }
            }
        }
        
        .carousel-dots {
            position: absolute;
            bottom: 1rem;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 0.5rem;
            
            .carousel-dot {
                width: 8px;
                height: 8px;
                border-radius: 50%;
                background: rgba(255, 255, 255, 0.5);
                cursor: pointer;
                transition: all 0.3s;
            }
            
            .dot-active {
                background: #ff6b6b;
                width: 24px;
                border-radius: 4px;
            }
        }
        
        .carousel-arrow {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            width: 40px;
            height: 40px;
            background: rgba(0, 0, 0, 0.5);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            color: #fff;
            font-size: 1.5rem;
            transition: background 0.3s;
            
            &:hover {
                background: rgba(255, 107, 107, 0.8);
            }
        }
        
        .carousel-prev {
            left: 1rem;
        }
        
        .carousel-next {
            right: 1rem;
        }
    }
}

/* 分类导航 */
.category-section {
    .category-grid {
        display: grid;
        grid-template-columns: repeat(8, 1fr);
        gap: 1rem;
    }
    
    .category-item {
        display: flex;
        flex-direction: column;
        align-items: center;
        padding: 1rem;
        cursor: pointer;
        transition: all 0.3s;
        border-radius: 8px;
        
        &:hover {
            background: #f5f5f5;
            transform: translateY(-3px);
        }
        
        .category-icon {
            width: 50px;
            height: 50px;
            background: #ffebf0;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #ff6b6b;
            margin-bottom: 0.5rem;
        }
        
        .category-name {
            font-size: 0.9rem;
            color: #333;
        }
    }
}

/* 限时抢购 */
.flash-sale-section {
    .section-header {
        display: flex;
        align-items: center;
        margin-bottom: 1rem;
        
        .section-title {
            font-size: 1.2rem;
            font-weight: 700;
            color: #ff6b6b;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .countdown {
            display: flex;
            align-items: center;
            gap: 0.3rem;
            margin-left: 1rem;
            
            .countdown-label {
                font-size: 0.85rem;
                color: #666;
            }
            
            .countdown-num {
                background: #333;
                color: #fff;
                padding: 0.2rem 0.5rem;
                border-radius: 4px;
                font-size: 0.9rem;
                font-weight: 600;
            }
            
            .countdown-colon {
                color: #333;
                font-weight: 600;
            }
        }
        
        .section-more {
            margin-left: auto;
            font-size: 0.9rem;
            color: #00a1d6;
            cursor: pointer;
            
            &:hover {
                color: #008ebf;
            }
        }
    }
    
    .flash-sale-list {
        display: flex;
        gap: 1rem;
        overflow-x: auto;
        padding-bottom: 0.5rem;
        
        .flash-sale-item {
            flex-shrink: 0;
            width: 200px;
            cursor: pointer;
            border-radius: 8px;
            overflow: hidden;
            transition: box-shadow 0.3s;
            
            &:hover {
                box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
            }
            
            .sale-cover {
                position: relative;
                width: 100%;
                height: 150px;
                
                img {
                    width: 100%;
                    height: 100%;
                    object-fit: cover;
                }
                
                .sale-tag {
                    position: absolute;
                    top: 0.5rem;
                    left: 0.5rem;
                    background: linear-gradient(135deg, #ff6b6b, #ff4757);
                    color: #fff;
                    padding: 0.2rem 0.6rem;
                    border-radius: 4px;
                    font-size: 0.8rem;
                    font-weight: 600;
                }
            }
            
            .sale-info {
                padding: 0.8rem;
                background: #fff;
                
                .sale-title {
                    font-size: 0.9rem;
                    color: #333;
                    margin-bottom: 0.5rem;
                    overflow: hidden;
                    text-overflow: ellipsis;
                    white-space: nowrap;
                }
                
                .sale-price {
                    display: flex;
                    align-items: baseline;
                    gap: 0.5rem;
                    margin-bottom: 0.5rem;
                    
                    .current-price {
                        font-size: 1.2rem;
                        font-weight: 700;
                        color: #ff6b6b;
                    }
                    
                    .original-price {
                        font-size: 0.8rem;
                        color: #999;
                        text-decoration: line-through;
                    }
                }
                
                .sale-progress {
                    .progress-bar {
                        width: 100%;
                        height: 6px;
                        background: #f0f0f0;
                        border-radius: 3px;
                        overflow: hidden;
                        margin-bottom: 0.3rem;
                        
                        .progress-fill {
                            height: 100%;
                            background: linear-gradient(90deg, #ff6b6b, #ff4757);
                            transition: width 0.3s;
                        }
                    }
                    
                    .progress-text {
                        font-size: 0.75rem;
                        color: #ff6b6b;
                    }
                }
            }
        }
    }
}

/* 商品网格 */
.hot-section,
.figure-section,
.periphery-section {
    .section-header {
        display: flex;
        align-items: center;
        margin-bottom: 1rem;
        
        .section-title {
            font-size: 1.2rem;
            font-weight: 700;
            color: #18191c;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        
        .section-tabs {
            display: flex;
            gap: 1rem;
            margin-left: 2rem;
            
            .tab-item {
                font-size: 0.95rem;
                color: #61666d;
                cursor: pointer;
                transition: color 0.3s;
                
                &:hover {
                    color: #00a1d6;
                }
            }
            
            .tab-active {
                color: #00a1d6;
                font-weight: 600;
            }
        }
        
        .section-more {
            margin-left: auto;
            font-size: 0.9rem;
            color: #00a1d6;
            cursor: pointer;
            
            &:hover {
                color: #008ebf;
            }
        }
    }
    
    .product-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
        gap: 1.5rem;
    }
    
    .product-card {
        cursor: pointer;
        border-radius: 8px;
        overflow: hidden;
        transition: all 0.3s;
        
        &:hover {
            transform: translateY(-5px);
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
            
            .product-hover {
                opacity: 1;
            }
        }
        
        .product-cover {
            position: relative;
            width: 100%;
            height: 180px;
            
            .cover-img {
                width: 100%;
                height: 100%;
                object-fit: cover;
            }
            
            .product-tags {
                position: absolute;
                top: 0.5rem;
                left: 0.5rem;
                display: flex;
                gap: 0.3rem;
                
                .tag-new {
                    background: #00a1d6;
                    color: #fff;
                    padding: 0.15rem 0.5rem;
                    border-radius: 3px;
                    font-size: 0.75rem;
                }
                
                .tag-hot {
                    background: #ff6b6b;
                    color: #fff;
                    padding: 0.15rem 0.5rem;
                    border-radius: 3px;
                    font-size: 0.75rem;
                }
            }
            
            .product-hover {
                position: absolute;
                bottom: 0;
                left: 0;
                right: 0;
                padding: 0.8rem;
                background: linear-gradient(transparent, rgba(0, 0, 0, 0.7));
                display: flex;
                justify-content: center;
                opacity: 0;
                transition: opacity 0.3s;
                
                .quick-buy-btn {
                    background: #ff6b6b;
                    border: none;
                    
                    &:hover {
                        background: #ff4757;
                    }
                }
            }
        }
        
        .product-info {
            padding: 0.8rem;
            
            .product-title {
                font-size: 0.95rem;
                color: #18191c;
                margin-bottom: 0.3rem;
                overflow: hidden;
                text-overflow: ellipsis;
                white-space: nowrap;
            }
            
            .product-desc {
                font-size: 0.8rem;
                color: #999;
                margin-bottom: 0.5rem;
                overflow: hidden;
                text-overflow: ellipsis;
                white-space: nowrap;
            }
            
            .product-price-row {
                display: flex;
                justify-content: space-between;
                align-items: center;
                margin-bottom: 0.5rem;
                
                .product-price {
                    display: flex;
                    align-items: baseline;
                    
                    .price-symbol {
                        font-size: 0.8rem;
                        color: #ff6b6b;
                    }
                    
                    .price-value {
                        font-size: 1.3rem;
                        font-weight: 700;
                        color: #ff6b6b;
                    }
                    
                    .price-original {
                        font-size: 0.8rem;
                        color: #999;
                        text-decoration: line-through;
                        margin-left: 0.5rem;
                    }
                }
                
                .product-sales {
                    font-size: 0.8rem;
                    color: #999;
                }
            }
            
            .product-shop {
                display: flex;
                align-items: center;
                gap: 0.5rem;
                padding-top: 0.5rem;
                border-top: 1px solid #f0f0f0;
                
                .shop-avatar {
                    width: 20px;
                    height: 20px;
                    border-radius: 50%;
                }
                
                .shop-name {
                    font-size: 0.75rem;
                    color: #666;
                }
            }
        }
    }
}

/* 购物车悬浮按钮 */
.cart-float {
    position: fixed;
    right: 3rem;
    bottom: 5rem;
    width: 50px;
    height: 50px;
    background: linear-gradient(135deg, #ff6b6b, #ff4757);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #fff;
    cursor: pointer;
    z-index: 100;
    box-shadow: 0 4px 15px rgba(255, 107, 107, 0.4);
    transition: transform 0.3s;
    
    &:hover {
        transform: scale(1.1);
    }
    
    .cart-badge {
        position: absolute;
        top: -5px;
        right: -5px;
        width: 20px;
        height: 20px;
        background: #fff;
        color: #ff6b6b;
        border-radius: 50%;
        font-size: 0.75rem;
        font-weight: 700;
        display: flex;
        align-items: center;
        justify-content: center;
    }
}

/* 购物车侧边栏 */
.cart-sidebar {
    position: fixed;
    top: 0;
    right: -400px;
    width: 400px;
    height: 100vh;
    background: #fff;
    box-shadow: -4px 0 20px rgba(0, 0, 0, 0.1);
    z-index: 1000;
    transition: right 0.3s ease;
    display: flex;
    flex-direction: column;
    
    &.cart-open {
        right: 0;
    }
    
    .cart-header {
        display: flex;
        align-items: center;
        padding: 1rem 1.5rem;
        border-bottom: 1px solid #f0f0f0;
        
        .cart-title {
            font-size: 1.1rem;
            font-weight: 700;
            color: #18191c;
        }
        
        .cart-clear {
            margin-left: auto;
            font-size: 0.85rem;
            color: #00a1d6;
            cursor: pointer;
            margin-right: 1rem;
        }
        
        .cart-close {
            font-size: 1.2rem;
            color: #666;
            cursor: pointer;
            
            &:hover {
                color: #ff6b6b;
            }
        }
    }
    
    .cart-empty {
        flex: 1;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        color: #999;
        
        p {
            margin-top: 1rem;
        }
    }
    
    .cart-list {
        flex: 1;
        overflow-y: auto;
        padding: 1rem;
        
        .cart-item {
            display: flex;
            padding: 1rem;
            border-bottom: 1px solid #f0f0f0;
            position: relative;
            
            .cart-item-cover {
                width: 80px;
                height: 80px;
                border-radius: 8px;
                object-fit: cover;
            }
            
            .cart-item-info {
                flex: 1;
                margin-left: 1rem;
                
                .cart-item-title {
                    font-size: 0.95rem;
                    color: #18191c;
                    margin-bottom: 0.5rem;
                }
                
                .cart-item-price {
                    font-size: 1rem;
                    font-weight: 700;
                    color: #ff6b6b;
                    margin-bottom: 0.5rem;
                }
                
                .cart-item-count {
                    display: flex;
                    align-items: center;
                    gap: 0.5rem;
                    
                    .count-num {
                        padding: 0 1rem;
                        font-size: 1rem;
                    }
                }
            }
            
            .cart-item-remove {
                position: absolute;
                top: 1rem;
                right: 1rem;
                color: #999;
                cursor: pointer;
                
                &:hover {
                    color: #ff6b6b;
                }
            }
        }
    }
    
    .cart-footer {
        padding: 1rem 1.5rem;
        border-top: 1px solid #f0f0f0;
        
        .cart-total {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
            
            .total-label {
                font-size: 1rem;
                color: #666;
            }
            
            .total-price {
                font-size: 1.5rem;
                font-weight: 700;
                color: #ff6b6b;
            }
        }
        
        .checkout-btn {
            width: 100%;
            background: linear-gradient(135deg, #ff6b6b, #ff4757);
            border: none;
            font-size: 1.1rem;
            font-weight: 600;
            padding: 0.8rem;
            
            &:hover {
                background: linear-gradient(135deg, #ff4757, #ff3742);
            }
        }
    }
}

/* 底部固定信息栏 */
.footer-section {
    margin-top: 2rem;
    background: linear-gradient(135deg, #f8f9fa, #e9ecef);
    text-align: center;
    
    .footer-content {
        max-width: 800px;
        margin: 0 auto;
    }
    
    .footer-title {
        font-size: 1.3rem;
        font-weight: 700;
        color: #18191c;
        margin-bottom: 1rem;
    }
    
    .footer-info {
        margin-bottom: 1rem;
        
        p {
            margin: 0.3rem 0;
            font-size: 0.95rem;
            color: #61666d;
        }
    }
    
    .footer-copyright {
        padding-top: 1rem;
        border-top: 1px solid #dee2e6;
        
        p {
            margin: 0;
            font-size: 0.85rem;
            color: #999;
        }
    }
}

@media screen and (max-width: 1024px) {
    .category-section .category-grid {
        grid-template-columns: repeat(4, 1fr);
    }
}

@media screen and (max-width: 768px) {
    .category-section .category-grid {
        grid-template-columns: repeat(4, 1fr);
    }
    
    .carousel-section .carousel-container {
        height: 200px;
    }
    
    .product-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}
</style>
