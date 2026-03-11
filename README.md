🧘 禅意空间 - 静心放松网页
一个简约优雅的禅意冥想网页，提供呼吸引导、背景音乐播放和禅语名言功能，帮助你放松身心、回归平静。
✨ 功能特性
表格
功能	说明
🌬️ 呼吸引导	8秒呼吸循环（吸气-屏息-呼气-屏息）
🎵 背景音乐	4种预设禅意音乐 + 支持本地上传
🎚️ 音量控制	可调节音量大小
📊 音频可视化	动态音浪效果随音乐跳动
💭 禅语名言	随机显示7条禅意名言
🎨 视觉动画	漂浮背景圆圈、竹叶摇曳效果
⌨️ 键盘快捷键	空格=冥想，M=音乐播放/暂停
📱 响应式设计	适配手机和电脑屏幕
🚀 快速开始
本地运行
下载项目文件
用浏览器打开 index.html
开始享受禅意时光
bash

编辑



# 或使用本地服务器
python -m http.server 8000
# 访问 http://localhost:8000
在线部署
本项目为纯静态网页，可快速部署到以下平台：
表格
平台	部署难度	费用
Vercel	⭐⭐	免费
Netlify	⭐⭐	免费
GitHub Pages	⭐⭐	免费
Gitee Pages	⭐⭐	免费
📁 项目结构
文本

编辑



zen-space/
├── index.html          # 主页面（包含HTML/CSS/JS）
├── README.md           # 项目说明文档
└── assets/             # 资源文件夹（可选）
    ├── images/         # 图片资源
    └── audio/          # 本地音频文件
🎹 使用说明
冥想功能
点击 「开始冥想」 按钮
跟随呼吸圆圈的节奏进行呼吸
按 空格键 可快速开始/停止
音乐功能
选择预设音乐（🌿自然 / 🎹钢琴 / 🧘冥想 / 🌧雨声）
或点击 「选择本地音乐文件」 上传自己的音频
使用播放/暂停、上一首、下一首控制音乐
拖动滑块调节音量
按 M键 可快速播放/暂停
音效功能
点击底部音效按钮切换自然声音（风声/流水/鸟鸣）
🎨 技术栈
HTML5 - 页面结构
CSS3 - 样式与动画
JavaScript - 交互逻辑
Web Audio API - 音频可视化
🌐 浏览器兼容性
表格
浏览器	支持情况
Chrome	✅ 完全支持
Firefox	✅ 完全支持
Safari	✅ 完全支持
Edge	✅ 完全支持
移动端	✅ 完全支持
📝 自定义修改
修改禅语名言
在 index.html 的 JavaScript 部分找到 quotes 数组：
javascript

编辑



const quotes = [
    "心若止水，自然清明。每一次呼吸，都是与自己的对话。",
    "静坐常思己过，闲谈莫论人非。",
    // 添加你的名言...
];
修改预设音乐
找到 presetTracks 对象，替换音频URL：
javascript

编辑



const presetTracks = {
    nature: {
        name: '🌿 自然风声',
        url: '你的音频链接.mp3'
    },
    // ...
};
修改配色方案
在 <style> 部分修改颜色变量：
css

编辑



/* 主色调 */
--primary-color: #a8e6cf;
--secondary-color: #dcedc1;
--text-color: #5d737e;
📄 许可证
本项目采用 MIT License 开源协议，可自由使用、修改和分发。
🙏 致谢
预设音频资源来自 Pixabay
灵感来源于传统禅修冥想练习
📬 反馈与建议
如有问题或建议，欢迎提交 Issue 或 Pull Request！
🧘 愿你在繁忙生活中找到内心的平静
Made with ❤️ by BabyQ
