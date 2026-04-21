<!--直播页面-->
<template>
    <div class="live-page">
        <!--返回顶部按钮-->
        <div id="back-top-btn-id" class="back-top-btn detail-btn-chosen common-btn-center based-box"
            @click="scrollToTop()">返回顶部</div>

        <!--搜索栏-->
        <SearchPanel class="search-box flex-based-container" />

        <!--直播分类导航-->
        <div class="category-nav common-box">
            <div class="category-title">热门分类</div>
            <div class="category-list">
                <span v-for="(cat, index) in categories" :key="index" class="category-item"
                    :class="{ 'category-active': currentCategory === index }" @click="changeCategory(index)">
                    {{ cat.name }}
                </span>
            </div>
        </div>

        <!--热门直播推荐（大图轮播）-->
        <div class="hot-live-section common-box">
            <div class="section-header">
                <span class="section-title">热门推荐</span>
                <span class="section-more">更多直播 ></span>
            </div>
            <div class="hot-live-container">
                <div class="hot-live-main" @click="enterLive(hotLives[0])">
                    <div class="live-cover-wrapper">
                        <img :src="hotLives[0].cover" :alt="hotLives[0].title" class="live-cover" />
                        <div class="live-badge hot-badge">
                            <el-icon><Fire /></el-icon>
                            热门
                        </div>
                        <div class="live-status">
                            <img src="@/assets/img/live/on-live.gif" class="live-gif" />
                            <span class="live-status-text">直播中</span>
                            <span class="live-viewers">{{ hotLives[0].viewers }}人观看</span>
                        </div>
                    </div>
                    <div class="live-info">
                        <div class="live-title">{{ hotLives[0].title }}</div>
                        <div class="live-up">
                            <img :src="hotLives[0].avatar" :alt="hotLives[0].upName" class="up-avatar" />
                            <span class="up-name">{{ hotLives[0].upName }}</span>
                            <span class="live-category">{{ hotLives[0].category }}</span>
                        </div>
                    </div>
                </div>
                <div class="hot-live-sidebar">
                    <div v-for="(item, index) in hotLives.slice(1, 5)" :key="index" class="sidebar-live-item"
                        @click="enterLive(item)">
                        <div class="sidebar-cover-wrapper">
                            <img :src="item.cover" :alt="item.title" class="sidebar-cover" />
                            <div class="sidebar-viewers">{{ item.viewers }}</div>
                        </div>
                        <div class="sidebar-info">
                            <div class="sidebar-title">{{ item.title }}</div>
                            <div class="sidebar-up">{{ item.upName }}</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!--直播列表区域-->
        <div class="live-list-section common-box">
            <div class="section-header">
                <span class="section-title">{{ categories[currentCategory].name }}直播</span>
                <div class="sort-options">
                    <span class="sort-item" :class="{ 'sort-active': currentSort === 'hot' }"
                        @click="currentSort = 'hot'">
                        热度
                    </span>
                    <span class="sort-item" :class="{ 'sort-active': currentSort === 'new' }"
                        @click="currentSort = 'new'">
                        最新
                    </span>
                </div>
            </div>
            <div class="live-grid">
                <div v-for="(item, index) in liveList" :key="index" class="live-card" @click="enterLive(item)">
                    <div class="live-card-cover">
                        <img :src="item.cover" :alt="item.title" class="card-cover-img" />
                        <div class="card-live-status">
                            <img src="@/assets/img/live/on-live.gif" class="card-live-gif" />
                            <span class="card-live-text">直播中</span>
                        </div>
                        <div class="card-viewers">
                            <el-icon><View /></el-icon>
                            {{ item.viewers }}
                        </div>
                        <div class="card-category">{{ item.category }}</div>
                    </div>
                    <div class="live-card-info">
                        <div class="live-card-title">{{ item.title }}</div>
                        <div class="live-card-up">
                            <img :src="item.avatar" :alt="item.upName" class="card-up-avatar" />
                            <span class="card-up-name">{{ item.upName }}</span>
                        </div>
                        <div class="live-card-tags">
                            <span v-for="(tag, tagIndex) in item.tags" :key="tagIndex" class="card-tag">
                                {{ tag }}
                            </span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!--直播排行榜-->
        <div class="rank-section common-box">
            <div class="section-header">
                <span class="section-title">直播排行榜</span>
                <div class="rank-tabs">
                    <span class="rank-tab" :class="{ 'tab-active': currentRankTab === 'hour' }"
                        @click="currentRankTab = 'hour'">
                        小时榜
                    </span>
                    <span class="rank-tab" :class="{ 'tab-active': currentRankTab === 'day' }"
                        @click="currentRankTab = 'day'">
                        日榜
                    </span>
                    <span class="rank-tab" :class="{ 'tab-active': currentRankTab === 'week' }"
                        @click="currentRankTab = 'week'">
                        周榜
                    </span>
                </div>
            </div>
            <div class="rank-list">
                <div v-for="(item, index) in rankList" :key="index" class="rank-item"
                    @click="enterLive(item)">
                    <div class="rank-number" :class="{ 'rank-top': index < 3 }">
                        {{ index + 1 }}
                    </div>
                    <div class="rank-cover">
                        <img :src="item.cover" :alt="item.title" />
                        <div class="rank-viewers">{{ item.viewers }}</div>
                    </div>
                    <div class="rank-info">
                        <div class="rank-title">{{ item.title }}</div>
                        <div class="rank-up">
                            <img :src="item.avatar" :alt="item.upName" class="rank-up-avatar" />
                            <span>{{ item.upName }}</span>
                        </div>
                    </div>
                    <div class="rank-hot">
                        <el-icon><Fire /></el-icon>
                        <span>{{ item.hotScore }}</span>
                    </div>
                </div>
            </div>
        </div>

        <!--我的关注-->
        <div class="follow-section common-box" v-if="false">
            <div class="section-header">
                <span class="section-title">我的关注</span>
                <span class="section-more">查看全部 ></span>
            </div>
            <div class="follow-list">
                <div v-for="(item, index) in followList" :key="index" class="follow-item">
                    <div class="follow-avatar-wrapper">
                        <img :src="item.avatar" :alt="item.upName" class="follow-avatar" />
                        <div class="follow-live-dot" v-if="item.isLive"></div>
                    </div>
                    <div class="follow-info">
                        <div class="follow-name">{{ item.upName }}</div>
                        <div class="follow-status" v-if="item.isLive">正在直播：{{ item.title }}</div>
                        <div class="follow-status" v-else>上次直播：{{ item.lastLive }}</div>
                    </div>
                    <div class="follow-action">
                        <el-button v-if="item.isLive" type="primary" size="small" @click.stop="enterLive(item)">
                            进入直播间
                        </el-button>
                        <el-button v-else size="small" @click.stop="followUp(item)">
                            关注
                        </el-button>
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
    Fire,
    VideoPlay
} from '@element-plus/icons-vue'
import SearchPanel from '@/components/search/SearchPanel.vue'
import liveData from '@/assets/data/liveData.json'

const router = useRouter()

const categories = [
    { name: '全部' },
    { name: '游戏' },
    { name: '娱乐' },
    { name: '音乐' },
    { name: '学习' },
    { name: '户外' },
    { name: '科技' }
]

const currentCategory = ref(0)
const currentSort = ref('hot')
const currentRankTab = ref('hour')

const hotLives = [
    {
        id: 1,
        title: '【中正评测】2025年显卡选购指南，性价比之选！',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '中正评测',
        category: '科技',
        viewers: '12.5万',
        tags: ['评测', '显卡', '电脑'],
        hotScore: '9856'
    },
    {
        id: 2,
        title: '网页版红警网页版手机平板点开就能玩',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '到底评什么',
        category: '游戏',
        viewers: '8.3万',
        tags: ['红警', '怀旧', '游戏'],
        hotScore: '8765'
    },
    {
        id: 3,
        title: '还不进来学英语，在等什么？',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: 'Coach-Shane',
        category: '学习',
        viewers: '5.2万',
        tags: ['英语', '学习', '教育'],
        hotScore: '7654'
    },
    {
        id: 4,
        title: '全网最大的线上自习室！',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '卷屋',
        category: '学习',
        viewers: '3.8万',
        tags: ['自习', '学习', '陪伴'],
        hotScore: '6543'
    },
    {
        id: 5,
        title: '美丽树林的雷声和雨声，放松睡眠，学习环境',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '自然音乐',
        category: '音乐',
        viewers: '2.5万',
        tags: ['白噪音', '放松', '睡眠'],
        hotScore: '5432'
    }
]

const liveList = [
    {
        id: 1,
        title: '【英雄联盟】新赛季冲分！钻石到大师之路',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '电竞小王子',
        category: '游戏',
        viewers: '15.2万',
        tags: ['LOL', '上分', '教学'],
        hotScore: '9856'
    },
    {
        id: 2,
        title: '【原神】4.5版本前瞻！新角色技能解析',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '原神攻略组',
        category: '游戏',
        viewers: '12.8万',
        tags: ['原神', '攻略', '前瞻'],
        hotScore: '8765'
    },
    {
        id: 3,
        title: '【唱歌】深夜治愈系歌姬，点歌随意~',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '音乐小天使',
        category: '音乐',
        viewers: '8.5万',
        tags: ['唱歌', '治愈', '点歌'],
        hotScore: '7654'
    },
    {
        id: 4,
        title: '【编程】Python入门到精通，免费教学！',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '程序员老王',
        category: '学习',
        viewers: '6.3万',
        tags: ['Python', '编程', '教学'],
        hotScore: '6543'
    },
    {
        id: 5,
        title: '【户外】徒步探险！深山老林探秘',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '户外探险家',
        category: '户外',
        viewers: '5.2万',
        tags: ['户外', '探险', '自然'],
        hotScore: '5432'
    },
    {
        id: 6,
        title: '【数码】最新旗舰手机横评，谁才是机皇？',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '科技数码控',
        category: '科技',
        viewers: '4.8万',
        tags: ['手机', '评测', '数码'],
        hotScore: '4321'
    },
    {
        id: 7,
        title: '【聊天】深夜电台，情感树洞等你来',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '知心姐姐',
        category: '娱乐',
        viewers: '3.5万',
        tags: ['聊天', '情感', '树洞'],
        hotScore: '3210'
    },
    {
        id: 8,
        title: '【绘画】板绘教学，从零开始学插画',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '插画师小A',
        category: '学习',
        viewers: '2.8万',
        tags: ['绘画', '板绘', '教学'],
        hotScore: '2109'
    }
]

const rankList = [
    {
        id: 1,
        title: '【英雄联盟】王者局教学，细节决定成败',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '职业选手小明',
        category: '游戏',
        viewers: '25.6万',
        hotScore: '98567'
    },
    {
        id: 2,
        title: '【抽奖】万元大奖等你来！关注即可参与',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '幸运主播',
        category: '娱乐',
        viewers: '18.3万',
        hotScore: '87654'
    },
    {
        id: 3,
        title: '【音乐】原创歌曲首秀！新歌发布会',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '原创音乐人',
        category: '音乐',
        viewers: '15.2万',
        hotScore: '76543'
    },
    {
        id: 4,
        title: '【游戏】新游戏首发体验，抢先试玩',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '游戏试玩官',
        category: '游戏',
        viewers: '12.1万',
        hotScore: '65432'
    },
    {
        id: 5,
        title: '【学习】考研冲刺！最后一个月如何复习',
        cover: require('@/assets/img/cover.jpeg'),
        avatar: require('@/assets/img/avater.png'),
        upName: '考研名师',
        category: '学习',
        viewers: '9.8万',
        hotScore: '54321'
    }
]

const followList = [
    {
        id: 1,
        upName: '中正评测',
        avatar: require('@/assets/img/avater.png'),
        isLive: true,
        title: '2025年显卡选购指南',
        lastLive: ''
    },
    {
        id: 2,
        upName: '原神攻略组',
        avatar: require('@/assets/img/avater.png'),
        isLive: false,
        title: '',
        lastLive: '昨天 20:00'
    },
    {
        id: 3,
        upName: '程序员老王',
        avatar: require('@/assets/img/avater.png'),
        isLive: true,
        title: 'Python入门教学',
        lastLive: ''
    }
]

const changeCategory = (index) => {
    currentCategory.value = index
    ElMessage.info(`切换到：${categories[index].name}`)
}

const enterLive = (item) => {
    ElMessage.info(`进入直播间：${item.upName} - ${item.title}`)
}

const followUp = (item) => {
    ElMessage.success(`关注了：${item.upName}`)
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
})

onBeforeUnmount(() => {
    const scrollToTopButton = document.getElementById('back-top-btn-id')
    window.removeEventListener('scroll', () => scrollToTopByBtn(scrollToTopButton))
})
</script>

<style lang="scss" scoped>
.live-page {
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
        background: #fb7299;
        color: #fff;
        
        &:hover {
            background: #fb7299;
            color: #fff;
        }
    }
}

/* 热门直播推荐 */
.hot-live-section {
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
    
    .hot-live-container {
        display: flex;
        gap: 1rem;
    }
    
    .hot-live-main {
        flex: 2;
        cursor: pointer;
        
        .live-cover-wrapper {
            position: relative;
            width: 100%;
            height: 300px;
            border-radius: 8px;
            overflow: hidden;
            margin-bottom: 0.8rem;
            
            .live-cover {
                width: 100%;
                height: 100%;
                object-fit: cover;
            }
            
            .live-badge {
                position: absolute;
                top: 0.5rem;
                left: 0.5rem;
                background: #ff6b6b;
                color: #fff;
                padding: 0.3rem 0.8rem;
                border-radius: 4px;
                font-size: 0.85rem;
                display: flex;
                align-items: center;
                gap: 0.3rem;
                
                .el-icon {
                    font-size: 1rem;
                }
            }
            
            .live-status {
                position: absolute;
                bottom: 0.5rem;
                left: 0.5rem;
                display: flex;
                align-items: center;
                gap: 0.5rem;
                
                .live-gif {
                    width: 40px;
                    height: 16px;
                }
                
                .live-status-text {
                    color: #fff;
                    font-size: 0.85rem;
                }
                
                .live-viewers {
                    color: #fff;
                    font-size: 0.85rem;
                    background: rgba(0, 0, 0, 0.5);
                    padding: 0.2rem 0.5rem;
                    border-radius: 4px;
                }
            }
        }
        
        .live-info {
            .live-title {
                font-size: 1.1rem;
                font-weight: 600;
                color: #18191c;
                margin-bottom: 0.5rem;
            }
            
            .live-up {
                display: flex;
                align-items: center;
                gap: 0.5rem;
                
                .up-avatar {
                    width: 30px;
                    height: 30px;
                    border-radius: 50%;
                }
                
                .up-name {
                    font-size: 0.95rem;
                    color: #61666d;
                }
                
                .live-category {
                    font-size: 0.85rem;
                    color: #00a1d6;
                    background: #e8f5fc;
                    padding: 0.2rem 0.5rem;
                    border-radius: 4px;
                }
            }
        }
    }
    
    .hot-live-sidebar {
        flex: 1;
        display: flex;
        flex-direction: column;
        gap: 0.8rem;
        
        .sidebar-live-item {
            display: flex;
            gap: 0.8rem;
            cursor: pointer;
            padding: 0.5rem;
            border-radius: 8px;
            transition: background 0.3s;
            
            &:hover {
                background: #f4f4f4;
            }
            
            .sidebar-cover-wrapper {
                position: relative;
                width: 120px;
                height: 70px;
                border-radius: 4px;
                overflow: hidden;
                flex-shrink: 0;
                
                .sidebar-cover {
                    width: 100%;
                    height: 100%;
                    object-fit: cover;
                }
                
                .sidebar-viewers {
                    position: absolute;
                    bottom: 0.2rem;
                    right: 0.2rem;
                    font-size: 0.75rem;
                    color: #fff;
                    background: rgba(0, 0, 0, 0.5);
                    padding: 0.1rem 0.4rem;
                    border-radius: 3px;
                }
            }
            
            .sidebar-info {
                flex: 1;
                display: flex;
                flex-direction: column;
                justify-content: center;
                
                .sidebar-title {
                    font-size: 0.9rem;
                    color: #18191c;
                    margin-bottom: 0.3rem;
                    overflow: hidden;
                    text-overflow: ellipsis;
                    white-space: nowrap;
                }
                
                .sidebar-up {
                    font-size: 0.8rem;
                    color: #999;
                }
            }
        }
    }
}

/* 直播列表 */
.live-list-section {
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
        
        .sort-options {
            display: flex;
            gap: 1rem;
            
            .sort-item {
                font-size: 0.95rem;
                color: #61666d;
                cursor: pointer;
                transition: color 0.3s;
                
                &:hover {
                    color: #00a1d6;
                }
            }
            
            .sort-active {
                color: #00a1d6;
                font-weight: 600;
            }
        }
    }
    
    .live-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
        gap: 1.5rem;
    }
    
    .live-card {
        cursor: pointer;
        transition: transform 0.3s;
        
        &:hover {
            transform: translateY(-5px);
            
            .live-card-cover {
                box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
            }
        }
        
        .live-card-cover {
            position: relative;
            width: 100%;
            height: 150px;
            border-radius: 8px;
            overflow: hidden;
            margin-bottom: 0.8rem;
            transition: box-shadow 0.3s;
            
            .card-cover-img {
                width: 100%;
                height: 100%;
                object-fit: cover;
            }
            
            .card-live-status {
                position: absolute;
                top: 0.5rem;
                left: 0.5rem;
                display: flex;
                align-items: center;
                gap: 0.3rem;
                
                .card-live-gif {
                    width: 35px;
                    height: 14px;
                }
                
                .card-live-text {
                    color: #fff;
                    font-size: 0.75rem;
                }
            }
            
            .card-viewers {
                position: absolute;
                bottom: 0.5rem;
                left: 0.5rem;
                display: flex;
                align-items: center;
                gap: 0.3rem;
                font-size: 0.8rem;
                color: #fff;
                background: rgba(0, 0, 0, 0.5);
                padding: 0.2rem 0.5rem;
                border-radius: 4px;
                
                .el-icon {
                    font-size: 0.85rem;
                }
            }
            
            .card-category {
                position: absolute;
                bottom: 0.5rem;
                right: 0.5rem;
                font-size: 0.75rem;
                color: #fff;
                background: rgba(0, 161, 214, 0.8);
                padding: 0.2rem 0.5rem;
                border-radius: 4px;
            }
        }
        
        .live-card-info {
            .live-card-title {
                font-size: 0.95rem;
                font-weight: 600;
                color: #18191c;
                margin-bottom: 0.5rem;
                overflow: hidden;
                text-overflow: ellipsis;
                white-space: nowrap;
            }
            
            .live-card-up {
                display: flex;
                align-items: center;
                gap: 0.5rem;
                margin-bottom: 0.5rem;
                
                .card-up-avatar {
                    width: 24px;
                    height: 24px;
                    border-radius: 50%;
                }
                
                .card-up-name {
                    font-size: 0.85rem;
                    color: #61666d;
                }
            }
            
            .live-card-tags {
                display: flex;
                gap: 0.3rem;
                flex-wrap: wrap;
                
                .card-tag {
                    font-size: 0.75rem;
                    padding: 0.15rem 0.5rem;
                    background: #f4f4f4;
                    color: #999;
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
        
        .rank-tabs {
            display: flex;
            gap: 0.5rem;
            
            .rank-tab {
                padding: 0.3rem 1rem;
                background: #f4f4f4;
                border-radius: 20px;
                cursor: pointer;
                font-size: 0.85rem;
                color: #61666d;
                transition: all 0.3s;
                
                &:hover {
                    background: #e4e4e4;
                }
            }
            
            .tab-active {
                background: #00a1d6;
                color: #fff;
                
                &:hover {
                    background: #00a1d6;
                }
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
            color: #ff6b6b;
            font-size: 1.4rem;
        }
        
        .rank-cover {
            position: relative;
            width: 80px;
            height: 50px;
            border-radius: 4px;
            overflow: hidden;
            margin-right: 1rem;
            
            img {
                width: 100%;
                height: 100%;
                object-fit: cover;
            }
            
            .rank-viewers {
                position: absolute;
                bottom: 0.1rem;
                right: 0.3rem;
                font-size: 0.7rem;
                color: #fff;
                background: rgba(0, 0, 0, 0.5);
                padding: 0.1rem 0.3rem;
                border-radius: 3px;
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
            
            .rank-up {
                display: flex;
                align-items: center;
                gap: 0.3rem;
                font-size: 0.85rem;
                color: #999;
                
                .rank-up-avatar {
                    width: 20px;
                    height: 20px;
                    border-radius: 50%;
                }
            }
        }
        
        .rank-hot {
            display: flex;
            align-items: center;
            gap: 0.3rem;
            font-size: 1rem;
            font-weight: 600;
            color: #ff6b6b;
            
            .el-icon {
                font-size: 1.1rem;
            }
        }
    }
}

/* 关注列表 */
.follow-section {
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
    
    .follow-list {
        display: flex;
        flex-direction: column;
        gap: 0.8rem;
    }
    
    .follow-item {
        display: flex;
        align-items: center;
        padding: 0.8rem;
        border-radius: 8px;
        cursor: pointer;
        transition: background 0.3s;
        
        &:hover {
            background: #f4f4f4;
        }
        
        .follow-avatar-wrapper {
            position: relative;
            margin-right: 1rem;
            
            .follow-avatar {
                width: 50px;
                height: 50px;
                border-radius: 50%;
            }
            
            .follow-live-dot {
                position: absolute;
                bottom: 0;
                right: 0;
                width: 12px;
                height: 12px;
                background: #ff6b6b;
                border-radius: 50%;
                border: 2px solid #fff;
            }
        }
        
        .follow-info {
            flex: 1;
            
            .follow-name {
                font-size: 1rem;
                font-weight: 600;
                color: #18191c;
                margin-bottom: 0.3rem;
            }
            
            .follow-status {
                font-size: 0.85rem;
                color: #999;
            }
        }
        
        .follow-action {
            // 按钮区域
        }
    }
}

@media screen and (max-width: 1024px) {
    .hot-live-container {
        flex-direction: column;
    }
    
    .hot-live-sidebar {
        flex-direction: row;
        flex-wrap: wrap;
    }
}

@media screen and (max-width: 768px) {
    .live-grid {
        grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
    }
    
    .hot-live-main .live-cover-wrapper {
        height: 200px;
    }
}
</style>
