<template>
  <div class="map-container">
    <div id="tdtMap" class="map"></div>
    <div v-if="isLoading" class="loading-overlay">正在加载高清卫星影像...</div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';

// 天地图TK
const TDT_TK = '43a7db70efc448cea9641513fb6334d1'; 

const isLoading = ref(true);
let mapInstance = null;

// 需要标注的点位数据
const points = [
  { name: '涉案中心', lng: 118.610000, lat: 37.592000 },
  { name: '市二中', lng: 118.667000, lat: 37.394000 },
  { name: '驾考中心', lng: 118.795000, lat: 37.423000 },
  { name: '利辉站', lng: 118.627000, lat: 38.027000 },
  { name: '合盛铜业', lng: 118.794000, lat: 37.457000 },
  { name: '银海辉阳', lng: 118.625000, lat: 38.027700 },
  { name: '金河津辉', lng: 118.625000, lat: 38.026500 },
  { name: '垦利宏泰', lng: 118.876000, lat: 37.485000 },
  { name: '广饶盐化', lng: 118.460000, lat: 37.170000 },
  { name: '利津鑫元', lng: 118.659000, lat: 38.051200 }
];

// 动态加载天地图脚本 (防止全局污染和异步加载白屏问题)
const loadTianditu = () => {
  return new Promise((resolve, reject) => {
    if (window.T) {
      resolve(window.T);
      return;
    }
    const script = document.createElement('script');
    script.type = 'text/javascript';
    script.src = `https://api.tianditu.gov.cn/api?v=4.0&tk=${TDT_TK}`;
    script.onerror = reject;
    script.onload = () => {
      resolve(window.T);
    };
    document.head.appendChild(script);
  });
};

// 初始化地图组件
const initMap = async () => {
  try {
    const T = await loadTianditu();
    isLoading.value = false;

    // 实例化地图
    mapInstance = new T.Map('tdtMap');
    
    // 设置地图类型为“卫星混合地图” (卫星影像 + 路网/注记)
    mapInstance.setMapType(window.TMAP_HYBRID_MAP);

    // 限制最小缩放级别为 3 或 4，这样缩小时就不会露出世界地图的循环边界了！
    mapInstance.setMinZoom(4);

    // 计算中心点 (取第一个点作为初始中心，或根据所有点计算包围盒)
    const centerLngLat = new T.LngLat(118.650000, 37.600000);
    mapInstance.centerAndZoom(centerLngLat, 10);

    // 允许鼠标滚轮缩放
    mapInstance.enableScrollWheelZoom();

    // 遍历渲染点位和标注
    points.forEach(point => {
      const lnglat = new T.LngLat(point.lng, point.lat);
      
      // 创建红点标记
      const marker = new T.Marker(lnglat);
      mapInstance.addOverLay(marker);

      // 创建文字标签 (Label) 紧挨着标记
      const label = new T.Label({
        text: point.name,
        position: lnglat,
        offset: new T.Point(15, -20) // 设置偏移量，避免文字遮挡图标
      });
      
      // 设置标签的样式（暗黑半透明风格，更契合卫星图环境）
      label.setBackgroundColor('rgba(0, 0, 0, 0.6)');
      label.setFontColor('#ffffff');
      label.setBorderLine('1px solid #4facfe');
      
      mapInstance.addOverLay(label);
    });

  } catch (error) {
    console.error('天地图加载失败:', error);
    alert('地图加载失败，请检查网络或确认 TK 是否有效。');
  }
};

onMounted(() => {
  initMap();
});

onBeforeUnmount(() => {
  // 组件销毁时清理地图实例，释放内存
  if (mapInstance) {
    mapInstance.clearOverLays();
    mapInstance = null;
  }
});
</script>

<style scoped>
.map-container {
  position: relative;
  width: 100%;
  height: 100%;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.map {
  width: 100%;
  height: 100%;
}

.loading-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(20, 20, 20, 0.8);
  color: #fff;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 16px;
  z-index: 10;
}

:deep(.tdt-control-copyright) {
  opacity: 0.7;
}

:deep(.tdt-label) {
  border-radius: 4px;
}
</style>