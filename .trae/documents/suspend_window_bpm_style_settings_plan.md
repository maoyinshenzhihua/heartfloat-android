# 悬浮窗BPM显示样式自定义设置模块实现计划

## 一、概述

为HeartFloat应用添加一个完整的设置模块，用于自定义悬浮窗中BPM相关元素的显示样式，包括文字大小、相对位置、字体和颜色设置。

## 二、文件结构

需要创建和修改的文件：

### 新建文件
1. `SettingsActivity.kt` - 设置页面Activity
2. `SettingsManager.kt` - 设置管理类（单例）
3. `FontManager.kt` - 字体管理类
4. `activity_settings.xml` - 设置页面布局
5. `dialog_color_picker.xml` - 颜色选择器对话框布局
6. `dialog_position_preview.xml` - 位置预览对话框布局
7. `item_preset_color.xml` - 预设颜色列表项布局

### 修改文件
1. `float_layout.xml` - 修改悬浮窗布局以支持动态样式
2. `FloatingWindowManager.kt` - 应用设置到悬浮窗
3. `MainActivity.kt` - 添加设置入口
4. `activity_main.xml` - 添加设置按钮
5. `strings.xml` - 添加新的字符串资源
6. `colors.xml` - 添加预设颜色
7. `AndroidManifest.xml` - 注册SettingsActivity

## 三、详细实现步骤

### 步骤1：创建设置管理类 (SettingsManager.kt)

**功能说明：**
- 使用SharedPreferences存储所有设置项
- 提供默认值常量
- 提供设置项的getter/setter方法
- 提供设置变更监听接口

**设置项定义：**
```kotlin
// BPM数字设置
KEY_BPM_TEXT_SIZE: Int (默认: 36, 范围: 12-48)
KEY_BPM_TEXT_COLOR: Int (默认: #FF6B6B)
KEY_BPM_TEXT_FONT: String (默认: "default")

// BPM文字设置
KEY_BPM_LABEL_SIZE: Int (默认: 14, 范围: 8-32)
KEY_BPM_LABEL_COLOR: Int (默认: #FFFFFF)
KEY_BPM_LABEL_FONT: String (默认: "default")

// 相对位置设置
KEY_BPM_POSITION: Int (默认: POSITION_RIGHT)
  - POSITION_TOP = 0
  - POSITION_BOTTOM = 1
  - POSITION_LEFT = 2
  - POSITION_RIGHT = 3

// 自定义字体路径列表
KEY_CUSTOM_FONTS: Set<String> (默认: 空集合)
```

### 步骤2：创建字体管理类 (FontManager.kt)

**功能说明：**
- 管理系统内置字体列表
- 处理自定义字体文件的导入和存储
- 提供字体文件路径获取方法
- 支持字体预览

**内置字体选项：**
- Default (系统默认)
- Sans-serif
- Serif
- Monospace
- Sans-serif-condensed
- Serif-monospace

**自定义字体功能：**
- 使用Storage Access Framework (SAF)选择字体文件
- 将字体文件复制到应用私有目录
- 支持TTF和OTF格式

### 步骤3：修改悬浮窗布局 (float_layout.xml)

**修改方案：**
- 使用FrameLayout或ConstraintLayout作为根布局
- 为BPM数字和BPM文字分别设置ID
- 支持动态调整布局方向（水平/垂直）
- 添加透明背景支持

```xml
<FrameLayout>
  <LinearLayout (动态设置orientation)>
    <TextView id="tvBpmNumber" />
    <TextView id="tvBpmLabel" />
  </LinearLayout>
</FrameLayout>
```

### 步骤4：修改FloatingWindowManager.kt

**新增功能：**
- 在showFloatingWindow()中应用所有设置
- 添加applySettings()方法应用样式
- 监听设置变更，实时更新悬浮窗样式
- 处理字体加载和颜色设置

**核心方法：**
```kotlin
fun applySettings() {
  applyTextSizes()
  applyColors()
  applyFonts()
  applyPosition()
}
```

### 步骤5：创建设置页面布局 (activity_settings.xml)

**布局结构：**
```
ScrollView
├── Toolbar (标题栏，带返回按钮)
├── BPM数字设置卡片
│   ├── 文字大小滑块 (12-48px)
│   ├── 颜色选择器入口
│   ├── 字体选择下拉菜单
│   └── 实时预览区域
├── BPM文字设置卡片
│   ├── 文字大小滑块 (8-32px)
│   ├── 颜色选择器入口
│   ├── 字体选择下拉菜单
│   └── 实时预览区域
├── 相对位置设置卡片
│   ├── 位置选择按钮组 (上下左右)
│   └── 位置预览示意图
├── 预设方案卡片
│   └── 预设颜色方案列表
├── 字体管理卡片
│   ├── 导入字体按钮
│   └── 已导入字体列表
└── 恢复默认按钮
```

### 步骤6：创建SettingsActivity.kt

**功能实现：**

1. **文字大小调整**
   - 使用SeekBar实现滑块
   - 显示当前数值
   - 实时预览效果
   - "恢复默认"按钮

2. **相对位置设置**
   - 使用RadioGroup实现四方向选择
   - 位置预览示意图（自定义View绘制）
   - 实时更新悬浮窗

3. **字体设置**
   - Spinner下拉菜单选择字体
   - 字体导入功能（使用Intent.ACTION_OPEN_DOCUMENT）
   - 导入字体列表显示
   - 字体预览效果

4. **颜色自定义**
   - 自定义ColorPickerDialog
   - RGB滑块
   - HSL滑块
   - 透明度滑块
   - 颜色预览
   - 预设颜色快速选择

### 步骤7：创建颜色选择器对话框

**ColorPickerDialog实现：**
- 继承DialogFragment
- 支持RGB模式切换
- 支持HSL模式切换
- 透明度调节
- 颜色预览区域
- 预设颜色网格
- 确定/取消按钮

### 步骤8：修改MainActivity添加设置入口

**修改内容：**
- 在activity_main.xml添加设置按钮（齿轮图标）
- 在MainActivity.kt添加设置按钮点击事件
- 跳转到SettingsActivity

### 步骤9：添加字符串资源

**新增字符串：**
```xml
<!-- 设置页面 -->
<string name="settings">设置</string>
<string name="bpm_number_settings">BPM数字设置</string>
<string name="bpm_label_settings">BPM文字设置</string>
<string name="text_size">文字大小</string>
<string name="text_color">文字颜色</string>
<string name="font">字体</string>
<string name="position_settings">位置设置</string>
<string name="position_top">上方</string>
<string name="position_bottom">下方</string>
<string name="position_left">左侧</string>
<string name="position_right">右侧</string>
<string name="preset_schemes">预设方案</string>
<string name="font_management">字体管理</string>
<string name="import_font">导入字体</string>
<string name="restore_default">恢复默认</string>
<string name="preview">预览</string>
<string name="rgb_mode">RGB模式</string>
<string name="hsl_mode">HSL模式</string>
<string name="opacity">透明度</string>
<string name="select_color">选择颜色</string>
<string name="custom_fonts">自定义字体</string>
<string name="delete_font">删除字体</string>
```

### 步骤10：注册Activity和权限

**AndroidManifest.xml修改：**
```xml
<activity 
    android:name=".SettingsActivity"
    android:exported="false"
    android:label="@string/settings"
    android:theme="@style/Theme.HeartFloat" />
```

## 四、技术要点

### 4.1 实时预览实现
- 在设置页面底部添加预览区域
- 使用与悬浮窗相同的布局结构
- 设置变更时立即更新预览

### 4.2 字体导入实现
```kotlin
// 使用SAF选择文件
val intent = Intent(Intent.ACTION_OPEN_DOCUMENT).apply {
    addCategory(Intent.CATEGORY_OPENABLE)
    type = "*/*"
    putExtra(Intent.EXTRA_MIME_TYPES, arrayOf("font/ttf", "font/otf", "application/x-font-ttf", "application/x-font-otf"))
}
startActivityForResult(intent, REQUEST_CODE_IMPORT_FONT)

// 复制文件到私有目录
val inputStream = contentResolver.openInputStream(uri)
val outputFile = File(filesDir, "fonts/${fileName}")
// 复制文件...
```

### 4.3 颜色选择器实现
- 使用自定义View绘制色轮或色谱
- RGB滑块使用三个SeekBar
- HSL转换使用ColorUtils工具类
- 透明度使用单独的SeekBar

### 4.4 设置实时生效
- SettingsManager提供监听接口
- FloatingWindowManager注册监听
- 设置变更时调用applySettings()

## 五、实现顺序

1. **第一阶段：基础架构**
   - 创建SettingsManager.kt
   - 创建FontManager.kt
   - 修改float_layout.xml

2. **第二阶段：悬浮窗样式应用**
   - 修改FloatingWindowManager.kt
   - 实现样式应用逻辑

3. **第三阶段：设置页面UI**
   - 创建activity_settings.xml
   - 创建SettingsActivity.kt基础框架

4. **第四阶段：功能实现**
   - 实现文字大小调整
   - 实现颜色选择器
   - 实现字体选择和导入
   - 实现位置设置

5. **第五阶段：集成和测试**
   - 修改MainActivity添加入口
   - 添加字符串资源
   - 注册Activity
   - 构建测试

## 六、预期效果

用户可以：
1. 通过滑块调整BPM数字和文字的大小
2. 为BPM数字和文字分别选择颜色
3. 选择系统内置字体或导入自定义字体
4. 设置BPM文字相对于数字的位置
5. 所有设置实时预览并自动保存
6. 一键恢复默认设置
