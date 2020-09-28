欢迎使用高德地图Flutter插件！

### 插件除了由Fluttify生成的原生接口绑定外，主要分为6个文件
- `amap_view.widget.dart`: `AmapView`是主要的负责显示地图的widget。
- `amap_controller.dart`: `AmapController`会在地图创建完成的回调中传给dart端，此时可以通过调用`AmapController`来控制地图。
- `amap_service.dart`: 存放所有与地图无直接联系的功能，比如说转换坐标。
- `map_delegates.dart`: 存放回调类。
- `models.dart`: 存放模型类。

本wiki将参考官方文档，并结合插件实现来组织wiki。官方文档请参考[Android](https://lbs.amap.com/api/android-sdk/summary), [iOS](https://lbs.amap.com/api/ios-sdk/summary).