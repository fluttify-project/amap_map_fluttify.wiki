# 获取POI数据
高德提供了千万级别的 POI（Point of Interest，兴趣点）。在地图表达中，一个 POI 可代表一栋大厦、一家商铺、一处景点等等。通过POI搜索，完成找餐馆、找景点、找厕所等等的功能。地图 SDK 的搜索功能提供多种获取 POI 数据的接口，下文将逐一介绍。

## 关键字检索POI
根据关键字检索适用于在某个城市搜索某个名称相关的POI，例如：查找北京市的“肯德基”。

*注意：<br/>
1、关键字未设置城市信息（默认为全国搜索）时，如果涉及多个城市数据返回，仅会返回建议城市，请根据APP需求，选取城市进行搜索。<br/>
2、不设置POI的类别，默认返回“餐饮服务”、“商务住宅”、“生活服务”这三种类别的POI，下方提供了POI分类码表，请按照列表内容设置希望检索的POI类型。（建议使用POI类型的代码进行检索）<br/>*
实现关键字检索的步骤如下：
```dart
final poiList = await AmapSearch.instance.searchKeyword(
  '关键字',
  city: '城市',
);
```
此方法会返回一个[Poi](https://pub.flutter-io.cn/documentation/amap_search_fluttify/latest/amap_search_fluttify/Poi-class.html)列表，`Poi`中包含了所有信息。

## 周边检索POI
适用于搜索某个位置附近的POI，可设置POI的类别，具体查询所在位置的餐饮类、住宅类POI，例如：查找天安门附近的厕所等等场景。<br/>
与关键字检索的唯一区别需要通过 `radius` 参数设置圆形查询范围。<br/>
```dart
final poiList = await AmapSearch.instance.searchAround(
  LatLng(29.08, 119.65),
  keyword: '关键字',
  type: '类型',
  city: '城市',
  radius: 1000, // 搜索半径
);
```

## 多边形内检索的POI(TODO)

## ID检索POI(TODO)

## 输入内容自动提示
输入提示是指根据用户输入的关键词，给出相应的提示信息，将最有可能的搜索词呈现给用户，以减少用户输入信息，提升用户体验。如：输入“方恒”，提示“方恒国际中心A座”，“方恒购物中心”等。<br/>
例如用户输入“高德”，输入框下方的列表会显示包含关键字字段的输入提示信息。显示效果如图所示：<br/>
![图](https://cache.amap.com/lbs/static/android_pic028.png)

实现输入提示的步骤如下：
```dart
final inputTipList = await AmapSearch.instance.fetchInputTips(
  '关键字',
  city: '城市',
);
```
返回类型为[InputTip](https://pub.flutter-io.cn/documentation/amap_search_fluttify/latest/amap_search_fluttify/InputTip-class.html)列表。
> 注意：<br/>
> a 、由于提示中会出现相同的关键字，但是这些关键字所在区域不同，使用时可以通过 `district`字段获得区域，也可以在提示时在关键字后加上区域。<br/>
> b、当 Tip 的 getPoiID() 返回空，并且 getPoint() 也返回空时，表示该提示词不是一个真实存在的 POI，这时区域、经纬度参数都是空的，此时可根据该提示词进行POI关键词搜索<br/>
> c、当 Tip 的 getPoiID() 返回不为空，但 getPoint() 返回空时，表示该提示词是一个公交线路名称，此时用这个id进行公交线路查询。<br/>
> d、当 Tip 的 getPoiID() 返回不为空，且 getPoint() 也不为空时，表示该提示词一个真实存在的POI，可直接显示在地图上。<br/>

## 道路沿途检索POI(TODO)