# 蒙皮 (Skinning)

在NUI中, 一个皮肤是在渲染Widget时候的样式集合

You can find example at Inventory/assets/skins/inventoryDefault.skin

## 皮肤选项

皮肤的样式有着如下的设置:

### 背景选项

* **background** - 在一个Widget后渲染的材质.
* **background-border** - 背景的边界, 这个边界是不受缩放影响的

```json
"background": "module_name:texture_name",
"background-border": {
    "top": 4,
    "bottom": 4,
    "left": 4,
    "right": 4
}
```

![Skin border](Skin-Border.png)

* **background-scale-mode** - 当Widget与其对应的背景区域大小不匹配的时候, 用于缩放背景的方法, 如果背景有边框, 这将对背景的内部区域引用 (原大小-边距=目标缩放). 可能的选项包括:
  * `stretch` - 图像被不均匀地拉伸以填充给定的空间.
  * `scale fit` - 对图像进行均匀缩放，以使图像接触绘制区域的边缘，而不会超过该边缘.
    * 简单地说, 对图像进行等比缩放, 如果一条边解除到绘制区域的边缘, 那么缩放就结束
  * `scale fill` - 对图像进行均匀缩放，以使图像填充绘图区域。裁剪图像中延伸过绘图区域的部分..
    * 简单地说, 对图像进行等比缩放, 让最短的边接触到绘制区域的边缘,同时,裁剪掉看不见的地方
  * `tiled` - 平铺图像以填充区域，而不拉伸或缩放图像, 从中间开始平铺

```json
"background-scale-mode": "scale fit"
```

### 大小选项

* **fixed-width** - (Integer) 固定绘制元素的宽度.
* **fixed-height** - (Integer) 固定绘制元素的高度.
* **min-width** - (Integer) 设置元素的最小宽度.
* **min-height** - (Integer) 设置元素的最小高度.
* **max-width** - (Integer) 设置元素的最大宽度-它不会超过此大小来填充空间.
* **max-height** - (Integer) 设置元素的最大高度-它不会超过此大小来填充空间.
* **align-horizontal** - (Enum) 如果一个元素的可用空间大于其最大宽度，则水平对齐方式如下 (left, right or center) 对应 (左对齐, 右对齐,中心对齐).
* **align-vertical** - (Enum) 如果一个元素的可用空间大于其最大高度，则垂直对齐方式如下 (top, bottom or middle) 对应 (上对齐, 下对齐,中间对齐).

```json
"fixed-width": 48,
"fixed-height": 48,
"align-horizontal": "right",
"align-vertical": "bottom"
```

### 内容选项

* **margin** - The space between the edges of the element and any content. Often this is the same or larger than the background-border so the content fits inside the border.
* **texture-scale-mode** - 对与某些元素,决定如何缩放材质.

```json
"margin": {
    "top": 4,
    "bottom": 4,
    "left": 4,
    "right": 4
},
"texture-scale-mode": "scale fit"
```


### 文本选项

* **font** - 目标字体.
* **text-color** - 文本颜色.
* **text-align-horizontal** - 文本内容的水平对齐方式.
* **text-align-vertical** - 文本内容的垂直对齐方式.
* **text-shadowed** - 文本是否应该有阴影 (true/false).
* **text-shadow-color** - 文本阴影的颜色（如果有的话）。

```json
"text-align-horizontal": "right",
"text-align-vertical": "bottom"
```

## 样式层级

蒙皮定义了样式的层次结构, with more specific styles inheriting and overriding from the broader styles.

* **Base** - 基本样式定义所有样式的核心设置.
* **Family** - 家族是一个字符串，用于为使用相同蒙皮的元素提供不同的外观. 例如，一个屏幕可能有普通的按钮，以及使用不同背景和字体的“时髦”按钮. 你可以理解为Unity中的Prefab Variant
* **Element**- 为不同类型的Widget提供设置.
* **Part** - 有些Widget有子Widget. 例如下拉列表有主按钮, 点击后,会出现一个按钮列表,所有Widget都有一个"Base"样式的定义,可以用于在不影响子Widget的情况下, 设置主Widget的样式.
* **Mode** - Widget可以有不同的模式(状态), 比如,当鼠标悬停在上面, 当鼠标点击它, 这些样式都是不同的, 依赖于当前Widget的State(状态).

```
Base
  +-Element
  |  +-Mode
  |  +-Part
  |    +-Mode
  +-Family
    +-Element
      +-Mode
      +-Part
        +-Mode
```

## 皮肤继承

蒙皮的最后一个特性是,它们可以互相继承, 如果你想要 弄一个和默认蒙皮很像的自定义蒙皮, 你可以这么做.
```javascript
{
    "inherit" : "default",
    "elements" : {
        // Any additions or changes.
    }
}
```

## 控制台命令

如果你想编辑蒙皮,当游戏正在运行的时候, 你可以使用 `reloadSkin <uri>` 指令来马上重载它, 你需要确保修改的皮肤文件是已经被部署了的, 在IntelliJ里代表着 _"Make Project..."_. 任何UI元素使用这个皮肤, 会立马被更新.

请注意，如果您更改了继承其他蒙皮的蒙皮，则在更新这些蒙皮之前，还需要重新加载父蒙皮.

___

_Tutorial adapted from [this forum post](http://forum.terasology.org/threads/nui.869/page-2#post-9655) created by [Immortius](https://github.com/Immortius)._  
_Translated by [MeguminLYQ](https://github.com/MeguminLYQ)._