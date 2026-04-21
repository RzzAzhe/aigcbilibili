<!--番剧页面-->
<template>
    <div class="bangumi-page">
        <!--返回顶部按钮-->
        <div id="back-top-btn-id" class="back-top-btn detail-btn-chosen common-btn-center based-box"
            @click="scrollToTop()">返回顶部</div>

        <!--搜索栏-->
        <SearchPanel class="search-box flex-based-container" />

        <!--番剧分类导航-->
        <div class="category-nav common-box">
            <div class="category-title">热门分类</div>
            <div class="category-list">
                <span v-for="(cat, index) in categories" :key="index" class="category-item"
                    :class="{ 'category-active': currentCategory === index }" @click="changeCategory(index)">
                    {{ cat.name }}
                </span>
            </div>
        </div>

        <!--轮播图区域-->
        <div class="carousel-section common-box">
            <div class="carousel-title">热门推荐</div>
            <div class="carousel-container">
                <div class="carousel-track" :style="{ transform: `translateX(-${currentSlide * 100}%)` }">
                    <div v-for="(item, index) in carouselData" :key="index" class="carousel-item">
                        <div class="carousel-cover">
                            <img :src="item.cover" :alt="item.title" class="carousel-img" />
                            <div class="carousel-overlay">
                                <div class="carousel-title">{{ item.title }}</div>
                                <div class="carousel-desc">{{ item.desc }}</div>
                                <div class="carousel-stats">
                                    <span class="stat-item">
                                        <el-icon><View /></el-icon>
                                        {{ item.playCount }}万播放
                                    </span>
                                    <span class="stat-item">
                                        <el-icon><ChatDotRound /></el-icon>
                                        {{ item.danmakuCount }}弹幕
                                    </span>
                                </div>
                            </div>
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

        <!--热门番剧列表-->
        <div class="bangumi-section common-box">
            <div class="section-header">
                <span class="section-title">{{ categories[currentCategory].name }}推荐</span>
                <span class="section-more">查看更多 ></span>
            </div>
            <div class="bangumi-grid">
                <div v-for="(item, index) in bangumiList" :key="index" class="bangumi-card"
                    @click="clickBangumi(item)">
                    <div class="bangumi-cover">
                        <img :src="item.cover" :alt="item.title" class="cover-img" />
                        <div class="cover-badge" v-if="item.update">
                            {{ item.update }}
                        </div>
                        <div class="cover-hover">
                            <el-icon class="play-icon"><VideoPlay /></el-icon>
                        </div>
                    </div>
                    <div class="bangumi-info">
                        <div class="bangumi-title">{{ item.title }}</div>
                        <div class="bangumi-stats">
                            <span class="stat">
                                <el-icon><View /></el-icon>
                                {{ item.playCount }}万
                            </span>
                            <span class="stat">
                                <el-icon><ChatDotRound /></el-icon>
                                {{ item.danmakuCount }}
                            </span>
                            <span class="stat" v-if="item.score">
                                <el-icon><Star /></el-icon>
                                {{ item.score }}分
                            </span>
                        </div>
                        <div class="bangumi-tags">
                            <span v-for="(tag, tagIndex) in item.tags" :key="tagIndex" class="tag-item">
                                {{ tag }}
                            </span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!--番剧排行榜-->
        <div class="rank-section common-box">
            <div class="section-header">
                <span class="section-title">番剧排行榜</span>
                <span class="section-more">查看完整榜单 ></span>
            </div>
            <div class="rank-list">
                <div v-for="(item, index) in rankList" :key="index" class="rank-item"
                    @click="clickBangumi(item)">
                    <div class="rank-number" :class="{ 'rank-top': index < 3 }">{{ index + 1 }}</div>
                    <div class="rank-cover">
                        <img :src="item.cover" :alt="item.title" />
                    </div>
                    <div class="rank-info">
                        <div class="rank-title">{{ item.title }}</div>
                        <div class="rank-desc">{{ item.desc }}</div>
                        <div class="rank-hot">
                            <el-icon><Fire /></el-icon>
                            热度 {{ item.hot }}万
                        </div>
                    </div>
                    <div class="rank-trend" v-if="item.trend">
                        <el-icon v-if="item.trend > 0" class="trend-up"><TrendCharts /></el-icon>
                        <el-icon v-else-if="item.trend < 0" class="trend-down"><TrendCharts /></el-icon>
                        <span>{{ Math.abs(item.trend) }}</span>
                    </div>
                </div>
            </div>
        </div>

        <!--新番时间表-->
        <div class="schedule-section common-box">
            <div class="section-header">
                <span class="section-title">新番时间表</span>
            </div>
            <div class="week-tabs">
                <span v-for="(day, index) in weekDays" :key="index" class="week-tab"
                    :class="{ 'week-active': currentWeekDay === index }" @click="currentWeekDay = index">
                    {{ day }}
                </span>
            </div>
            <div class="schedule-list">
                <div v-for="(item, index) in scheduleList[currentWeekDay]" :key="index" class="schedule-item">
                    <div class="schedule-time">{{ item.time }}</div>
                    <div class="schedule-cover">
                        <img :src="item.cover" :alt="item.title" />
                    </div>
                    <div class="schedule-info">
                        <div class="schedule-title">{{ item.title }}</div>
                        <div class="schedule-ep">{{ item.episode }}</div>
                    </div>
                    <div class="schedule-status">
                        <el-tag v-if="item.isNew" type="danger" effect="dark">更新</el-tag>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import {
    View,
    ChatDotRound,
    Star,
    Fire,
    ChevronLeft,
    ChevronRight,
    VideoPlay,
    TrendCharts
} from '@element-plus/icons-vue'
import SearchPanel from '@/components/search/SearchPanel.vue'

const router = useRouter()

const categories = [
    { name: '全部' },
    { name: '国产动画' },
    { name: '日本动画' },
    { name: '欧美动画' },
    { name: '剧场版' },
    { name: '动漫电影' }
]

const weekDays = ['周日', '周一', '周二', '周三', '周四', '周五', '周六']

const currentCategory = ref(0)
const currentWeekDay = ref(new Date().getDay())
const currentSlide = ref(0)

let carouselTimer = null

const carouselData = [
    {
        title: '仙逆',
        desc: '顺为凡，逆则仙，只在心中一念间',
        cover: require('@/assets/img/cover.jpeg'),
        playCount: '3.2',
        danmakuCount: '12.5万'
    },
    {
        title: '剑来',
        desc: '天道崩塌，我陈平安，唯有一剑',
        cover: require('@/assets/img/cover.jpeg'),
        playCount: '2.8',
        danmakuCount: '8.3万'
    },
    {
        title: '诡秘之主',
        desc: '蒸汽与机械的浪潮中，谁能触及非凡',
        cover: require('@/assets/img/cover.jpeg'),
        playCount: '4.1',
        danmakuCount: '15.2万'
    }
]

const bangumiList = [
    {
        id: 1,
        title: '仙逆',
        cover: require('@/assets/img/cover.jpeg'),
        update: '更新至第48话',
        playCount: '320',
        danmakuCount: '12.5万',
        score: '9.6',
        tags: ['玄幻', '热血', '战斗'],
        author: '耳根'
    },
    {
        id: 2,
        title: '剑来',
        cover: require('@/assets/img/cover.jpeg'),
        update: '更新至第36话',
        playCount: '280',
        danmakuCount: '8.3万',
        score: '9.4',
        tags: ['武侠', '古风', '励志'],
        author: '烽火戏诸侯'
    },
    {
        id: 3,
        title: '诡秘之主',
        cover: require('@/assets/img/cover.jpeg'),
        update: '更新至第52话',
        playCount: '410',
        danmakuCount: '15.2万',
        score: '9.7',
        tags: ['悬疑', '蒸汽朋克', '克苏鲁'],
        author: '爱潜水的乌贼'
    },
    {
        id: 4,
        title: '完美世界',
        cover: require('@/assets/img/cover.jpeg'),
        update: '更新至第180话',
        playCount: '520',
        danmakuCount: '20.1万',
        score: '9.2',
        tags: ['玄幻', '热血', '战斗'],
        author: '辰东'
    },
    {
        id: 5,
        title: '斗罗大陆',
        cover: require('@/assets/img/cover.jpeg'),
        update: '更新至第260话',
        playCount: '890',
        danmakuCount: '35.6万',
        score: '8.9',
        tags: ['玄幻', '热血', '战斗'],
        author: '唐家三少'
    },
    {
        id: 6,
        title: '斗破苍穹',
        cover: require('@/assets/img/cover.jpeg'),
        update: '更新至第120话',
        playCount: '650',
        danmakuCount: '28.3万',
        score: '9.1',
        tags: ['玄幻', '热血', '战斗'],
        author: '天蚕土豆'
    },
    {
        id: 7,
        title: '凡人修仙传',
        cover: require('@/assets/img/cover.jpeg'),
        update: '更新至第96话',
        playCount: '380',
        danmakuCount: '18.7万',
        score: '9.5',
        tags: ['玄幻', '修仙', '战斗'],
        author: '忘语'
    },
    {
        id: 8,
        title: '吞噬星空',
        cover: require('@/assets/img/cover.jpeg'),
        update: '更新至第85话',
        playCount: '420',
        danmakuCount: '16.4万',
        score: '9.3',
        tags: ['科幻', '热血', '战斗'],
        author: '我吃西红柿'
    }
]

const rankList = [
    {
        id: 1,
        title: '仙逆',
        cover: require('@/assets/img/cover.jpeg'),
        desc: '顺为凡，逆则仙',
        hot: '985',
        trend: 2
    },
    {
        id: 2,
        title: '诡秘之主',
        cover: require('@/assets/img/cover.jpeg'),
        desc: '蒸汽与机械的世界',
        hot: '876',
        trend: 5
    },
    {
        id: 3,
        title: '完美世界',
        cover: require('@/assets/img/cover.jpeg'),
        desc: '一粒尘可填海',
        hot: '765',
        trend: -1
    },
    {
        id: 4,
        title: '斗罗大陆',
        cover: require('@/assets/img/cover.jpeg'),
        desc: '唐门的传奇故事',
        hot: '654',
        trend: 0
    },
    {
        id: 5,
        title: '斗破苍穹',
        cover: require('@/assets/img/cover.jpeg'),
        desc: '三十年河东三十年河西',
        hot: '543',
        trend: 3
    }
]

const scheduleList = [
    [
        { time: '10:00', title: '仙逆', cover: require('@/assets/img/cover.jpeg'), episode: '第48话', isNew: true },
        { time: '12:00', title: '完美世界', cover: require('@/assets/img/cover.jpeg'), episode: '第180话', isNew: false },
        { time: '14:00', title: '斗罗大陆', cover: require('@/assets/img/cover.jpeg'), episode: '第260话', isNew: false },
        { time: '16:00', title: '斗破苍穹', cover: require('@/assets/img/cover.jpeg'), episode: '第120话', isNew: true }
    ],
    [
        { time: '10:00', title: '剑来', cover: require('@/assets/img/cover.jpeg'), episode: '第36话', isNew: false },
        { time: '12:00', title: '凡人修仙传', cover: require('@/assets/img/cover.jpeg'), episode: '第96话', isNew: true },
        { time: '14:00', title: '吞噬星空', cover: require('@/assets/img/cover.jpeg'), episode: '第85话', isNew: false }
    ],
    [
        { time: '10:00', title: '诡秘之主', cover: require('@/assets/img/cover.jpeg'), episode: '第52话', isNew: true },
        { time: '12:00', title: '仙逆', cover: require('@/assets/img/cover.jpeg'), episode: '第49话', isNew: false },
        { time: '14:00', title: '完美世界', cover: require('@/assets/img/cover.jpeg'), episode: '第181话', isNew: true }
    ],
    [
        { time: '10:00', title: '斗罗大陆', cover: require('@/assets/img/cover.jpeg'), episode: '第261话', isNew: false },
        { time: '12:00', title: '斗破苍穹', cover: require('@/assets/img/cover.jpeg'), episode: '第121话', isNew: false },
        { time: '14:00', title: '凡人修仙传', cover: require('@/assets/img/cover.jpeg'), episode: '第97话', isNew: true }
    ],
    [
        { time: '10:00', title: '剑来', cover: require('@/assets/img/cover.jpeg'), episode: '第37话', isNew: true },
        { time: '12:00', title: '吞噬星空', cover: require('@/assets/img/cover.jpeg'), episode: '第86话', isNew: false },
        { time: '14:00', title: '诡秘之主', cover: require('@/assets/img/cover.jpeg'), episode: '第53话', isNew: false }
    ],
    [
        { time: '10:00', title: '仙逆', cover: require('@/assets/img/cover.jpeg'), episode: '第50话', isNew: true },
        { time: '12:00', title: '完美世界', cover: require('@/assets/img/cover.jpeg'), episode: '第182话', isNew: false },
        { time: '14:00', title: '斗罗大陆', cover: require('@/assets/img/cover.jpeg'), episode: '第262话', isNew: false }
    ],
    [
        { time: '10:00', title: '斗破苍穹', cover: require('@/assets/img/cover.jpeg'), episode: '第122话', isNew: true },
        { time: '12:00', title: '凡人修仙传', cover: require('@/assets/img/cover.jpeg'), episode: '第98话', isNew: false },
        { time: '14:00', title: '剑来', cover: require('@/assets/img/cover.jpeg'), episode: '第38话', isNew: false }
    ]
]

const changeCategory = (index) => {
    currentCategory.value = index
    ElMessage.info(`切换到：${categories[index].name}`)
}

const clickBangumi = (item) => {
    ElMessage.info(`点击了番剧：${item.title}`)
}

const prevSlide = () => {
    currentSlide.value = (currentSlide.value - 1 + carouselData.length) % carouselData.length
}

const nextSlide = () => {
    currentSlide.value = (currentSlide.value + 1) % carouselData.length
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
    
    carouselTimer = setInterval(() => {
        nextSlide()
    }, 4000)
})

onBeforeUnmount(() => {
    const scrollToTopButton = document.getElementById('back-top-btn-id')
    window.removeEventListener('scroll', () => scrollToTopByBtn(scrollToTopButton))
    
    if (carouselTimer) {
        clearInterval(carouselTimer)
    }
})
</script>

<style lang="scss" scoped>
.bangumi-page {
    display: flex;
    flex-direction: column;
    padding: 0 1rem;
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

/* 分类导航 */
.category-nav {
    .category-title {
        font-size: 1.2rem;
        font-weight: 700;
        color: #18191c;
        margin-bottom: 1rem;
    }
    
    .category-list {
        display: flex;
        flex-wrap: wrap;
        gap: 0.5rem;
    }
    
    .category-item {
        padding: 0.5rem 1.2rem;
        background: #f4f4f4;
        border-radius: 20px;
        cursor: pointer;
        font-size: 0.95rem;
        color: #61666d;
        transition: all 0.3s;
        
        &:hover {
            background: #e4e4e4;
            color: #18191c;
        }
    }
    
    .category-active {
        background: #00a1d6;
        color: #fff;
        
        &:hover {
            background: #00a1d6;
            color: #fff;
        }
    }
}

/* 轮播图区域 */
.carousel-section {
    .carousel-title {
        font-size: 1.2rem;
        font-weight: 700;
        color: #18191c;
        margin-bottom: 1rem;
    }
    
    .carousel-container {
        position: relative;
        width: 100%;
        height: 300px;
        border-radius: 10px;
        overflow: hidden;
        
        .carousel-track {
            display: flex;
            height: 100%;
            transition: transform 0.5s ease;
        }
        
        .carousel-item {
            min-width: 100%;
            height: 100%;
            position: relative;
        }
        
        .carousel-cover {
            width: 100%;
            height: 100%;
            position: relative;
            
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
                background: linear-gradient(transparent, rgba(0, 0, 0, 0.8));
                color: #fff;
                
                .carousel-title {
                    font-size: 1.8rem;
                    font-weight: 700;
                    margin-bottom: 0.5rem;
                }
                
                .carousel-desc {
                    font-size: 1rem;
                    margin-bottom: 1rem;
                    opacity: 0.9;
                }
                
                .carousel-stats {
                    display: flex;
                    gap: 1.5rem;
                    
                    .stat-item {
                        display: flex;
                        align-items: center;
                        gap: 0.3rem;
                        
                        .el-icon {
                            font-size: 1.1rem;
                        }
                    }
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
            z-index: 10;
            
            .carousel-dot {
                width: 8px;
                height: 8px;
                border-radius: 50%;
                background: rgba(255, 255, 255, 0.5);
                cursor: pointer;
                transition: all 0.3s;
            }
            
            .dot-active {
                background: #fff;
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
            z-index: 10;
            color: #fff;
            font-size: 1.5rem;
            transition: background 0.3s;
            
            &:hover {
                background: rgba(0, 161, 214, 0.8);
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

/* 番剧列表区域 */
.bangumi-section {
    .section-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 1rem;
        
        .section-title {
            font-size: 1.2rem;
            font-weight: 700;
            color: #18191c;
        }
        
        .section-more {
            font-size: 0.9rem;
            color: #00a1d6;
            cursor: pointer;
            
            &:hover {
                color: #008ebf;
            }
        }
    }
    
    .bangumi-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
        gap: 1.5rem;
    }
    
    .bangumi-card {
        cursor: pointer;
        transition: transform 0.3s;
        
        &:hover {
            transform: translateY(-5px);
            
            .bangumi-cover {
                .cover-hover {
                    opacity: 1;
                }
            }
        }
        
        .bangumi-cover {
            position: relative;
            width: 100%;
            height: 140px;
            border-radius: 8px;
            overflow: hidden;
            margin-bottom: 0.8rem;
            
            .cover-img {
                width: 100%;
                height: 100%;
                object-fit: cover;
            }
            
            .cover-badge {
                position: absolute;
                bottom: 0.5rem;
                right: 0.5rem;
                background: rgba(0, 0, 0, 0.7);
                color: #fff;
                padding: 0.2rem 0.6rem;
                border-radius: 4px;
                font-size: 0.8rem;
            }
            
            .cover-hover {
                position: absolute;
                top: 0;
                left: 0;
                right: 0;
                bottom: 0;
                background: rgba(0, 0, 0, 0.5);
                display: flex;
                align-items: center;
                justify-content: center;
                opacity: 0;
                transition: opacity 0.3s;
                
                .play-icon {
                    font-size: 3rem;
                    color: #fff;
                }
            }
        }
        
        .bangumi-info {
            .bangumi-title {
                font-size: 1rem;
                font-weight: 600;
                color: #18191c;
                margin-bottom: 0.5rem;
                overflow: hidden;
                text-overflow: ellipsis;
                white-space: nowrap;
            }
            
            .bangumi-stats {
                display: flex;
                gap: 1rem;
                margin-bottom: 0.5rem;
                
                .stat {
                    display: flex;
                    align-items: center;
                    gap: 0.2rem;
                    font-size: 0.85rem;
                    color: #999;
                    
                    .el-icon {
                        font-size: 0.9rem;
                    }
                }
            }
            
            .bangumi-tags {
                display: flex;
                gap: 0.3rem;
                flex-wrap: wrap;
                
                .tag-item {
                    font-size: 0.75rem;
                    padding: 0.15rem 0.5rem;
                    background: #e8f5fc;
                    color: #00a1d6;
                    border-radius: 3px;
                }
            }
        }
    }
}

/* 排行榜 */
.rank-section {
    .section-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 1rem;
        
        .section-title {
            font-size: 1.2rem;
            font-weight: 700;
            color: #18191c;
        }
        
        .section-more {
            font-size: 0.9rem;
            color: #00a1d6;
            cursor: pointer;
            
            &:hover {
                color: #008ebf;
            }
        }
    }
    
    .rank-list {
        display: flex;
        flex-direction: column;
        gap: 1rem;
    }
    
    .rank-item {
        display: flex;
        align-items: center;
        padding: 0.8rem;
        border-radius: 8px;
        cursor: pointer;
        transition: background 0.3s;
        
        &:hover {
            background: #f4f4f4;
        }
        
        .rank-number {
            width: 30px;
            height: 30px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
            font-weight: 700;
            color: #999;
            margin-right: 1rem;
        }
        
        .rank-top {
            color: #00a1d6;
            font-size: 1.4rem;
        }
        
        .rank-cover {
            width: 60px;
            height: 40px;
            border-radius: 4px;
            overflow: hidden;
            margin-right: 1rem;
            
            img {
                width: 100%;
                height: 100%;
                object-fit: cover;
            }
        }
        
        .rank-info {
            flex: 1;
            
            .rank-title {
                font-size: 1rem;
                font-weight: 600;
                color: #18191c;
                margin-bottom: 0.3rem;
            }
            
            .rank-desc {
                font-size: 0.85rem;
                color: #999;
                margin-bottom: 0.3rem;
            }
            
            .rank-hot {
                display: flex;
                align-items: center;
                gap: 0.3rem;
                font-size: 0.85rem;
                color: #ff6b6b;
                
                .el-icon {
                    font-size: 0.9rem;
                }
            }
        }
        
        .rank-trend {
            display: flex;
            align-items: center;
            gap: 0.2rem;
            font-size: 0.85rem;
            
            .trend-up {
                color: #ff4757;
            }
            
            .trend-down {
                color: #2ed573;
                transform: rotate(180deg);
            }
        }
    }
}

/* 新番时间表 */
.schedule-section {
    .section-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 1rem;
        
        .section-title {
            font-size: 1.2rem;
            font-weight: 700;
            color: #18191c;
        }
    }
    
    .week-tabs {
        display: flex;
        gap: 0.5rem;
        margin-bottom: 1rem;
        
        .week-tab {
            padding: 0.5rem 1.2rem;
            background: #f4f4f4;
            border-radius: 20px;
            cursor: pointer;
            font-size: 0.95rem;
            color: #61666d;
            transition: all 0.3s;
            
            &:hover {
                background: #e4e4e4;
                color: #18191c;
            }
        }
        
        .week-active {
            background: #00a1d6;
            color: #fff;
            
            &:hover {
                background: #00a1d6;
                color: #fff;
            }
        }
    }
    
    .schedule-list {
        display: flex;
        flex-direction: column;
        gap: 0.8rem;
    }
    
    .schedule-item {
        display: flex;
        align-items: center;
        padding: 0.8rem;
        background: #fafafa;
        border-radius: 8px;
        cursor: pointer;
        transition: background 0.3s;
        
        &:hover {
            background: #f0f0f0;
        }
        
        .schedule-time {
            width: 60px;
            font-size: 0.95rem;
            font-weight: 600;
            color: #00a1d6;
        }
        
        .schedule-cover {
            width: 50px;
            height: 35px;
            border-radius: 4px;
            overflow: hidden;
            margin: 0 1rem;
            
            img {
                width: 100%;
                height: 100%;
                object-fit: cover;
            }
        }
        
        .schedule-info {
            flex: 1;
            
            .schedule-title {
                font-size: 0.95rem;
                font-weight: 600;
                color: #18191c;
                margin-bottom: 0.2rem;
            }
            
            .schedule-ep {
                font-size: 0.85rem;
                color: #999;
            }
        }
        
        .schedule-status {
            // 状态标签
        }
    }
}

@media screen and (max-width: 768px) {
    .bangumi-grid {
        grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    }
    
    .carousel-container {
        height: 200px;
    }
    
    .carousel-overlay {
        .carousel-title {
            font-size: 1.4rem;
        }
    }
}
</style>
