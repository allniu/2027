# HELLO 2027 · YANGFEI

电影级 3D 新年互动烟花体验，适配桌面与手机浏览器。

## 在线运行

GitHub Pages 部署完成后访问：

https://allniu.github.io/2027/

## 互动功能

- Three.js 3D 夜空、程序化城市天际线与星空
- 点击或触摸夜空指定位置发射烟花
- 烟花升空、拖尾、粒子爆炸、重力下坠与消散
- Unreal Bloom 后期辉光
- 自动烟花盛典，可手动开关
- 程序合成的发射与爆炸音效，可手动开关
- 根据访问者设备本地时间显示距离 2027 年元旦的倒计时
- 桌面/手机自适应布局，署名 YANGFEI

## 本地预览

使用 HTTP 服务打开（ES Modules 不能直接用 file:// 加载）：

```bash
python3 -m http.server 8000
```

访问 http://localhost:8000。

## 技术说明

Three.js 与后期处理模块通过 jsDelivr CDN 加载，首次访问需要网络连接。倒计时采用访问者设备本地时间。