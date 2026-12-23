# zaikan-awesome-prompts（AI 生图 / 改图 / 视频提示词手册）

整理了一套能直接复制改写的 **AI 商品摄影、海报排版、局部改图和图生视频提示词模板**，中英双语，去掉了没用的堆砌词（比如一长串“大师级、超高清、8K”），只保留真正影响画面的结构和光线描述。

可在 **[zaikan.design](https://zaikan.design)**（按用量付费、免订阅）直接试用，也可以配合 `zaikan-mcp` 在 Claude / Cursor 里批量调用。

- **English README**: [README.md](./README.md)

## 分类目录

- [商品摄影（product-photography.md）](./prompts/product-photography.md) — 棚拍白底、生活场景、窗边晨光、俯拍平铺
- [改图与局部保留（image-editing.md）](./prompts/image-editing.md) — 换背景、改局部颜色、保留标签与边缘、多参考图组合
- [图生视频与运镜（image-to-video.md）](./prompts/image-to-video.md) — 缓慢推近、环绕展示、微动氛围、首尾帧转场
- [海报与留白排版（posters-and-banners.md）](./prompts/posters-and-banners.md) — 右侧/上方留白、电商主图构图、活动 Banner

## 写提示词最稳的 4 条习惯

1. **改图先写“不动什么”**：把需要保留的轮廓、文字、标签、花纹和光线方向写在最前面，再写要改哪里。
2. **明确留白位置**：要做主图或海报时，直接写“右侧 30% 保持干净虚化，留出文字排版空间”。
3. **用具体的光和镜头代替形容词**：写“左侧柔光窗光、轻微接触阴影、85mm 浅景深”，比写“高级感、电影级”管用得多。
4. **视频拆开写主体动作和运镜**：分别写清楚“物体怎么动”和“镜头怎么移”，画面更稳、不容易变形。

## 许可

[MIT License](./LICENSE) — 欢迎自由复制、修改和转发。
