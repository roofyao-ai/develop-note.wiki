
###  方法名与类名的获取<br>
建议，先引入命名空间，减少代码量
```c# 
using System.Reflection;
```
获取C#类中类名
```c#
System.Reflection.MethodBase.GetCurrentMethod().DeclaringType.Name;
```
获取C#类中类名（包含命名空间）
```c#
System.Reflection.MethodBase.GetCurrentMethod().DeclaringType.FullName;
```
获取C# 类中方法名
```c#
System.Reflection.MethodBase.GetCurrentMethod().Name;
```
***
### 快捷的打印Log
使用前需要using如下
```c#
using UnityEngine;
using System.Reflection;
```
打印输出
```c#
Debug.LogFormat("{0} {1}", MethodBase.GetCurrentMethod().DeclaringType.Name, MethodBase.GetCurrentMethod().Name);
```
***
### 图片Image相关
用代码给Image替换资源图片，尺寸为图片的原始尺寸
```c#
public void SetImage(Image image, string resourceName) {
    Texture2D texture = Resources.Load(resourceName) as Texture2D;
    Sprite sprite = Sprite.Create(texture, new Rect(0f, 0f, texture.width, texture.height),
                                  new Vector2(0.5f, 0.5f), 1f);
    image.GetComponent<Image>().sprite = sprite;
}
```
改变图片的alpha值
```c#
public void SetAlpha(float alpha) {
    Color color = image.GetComponent<Image>().color;
    color.a = alpha;
    image.GetComponent<Image>().color = color;
}
```
### Scene相关操作
引用部分
```c#
using UnityEngine.SceneManagement;
```
跳转
```c#
SceneManager.LoadScene("Game", LoadSceneMode.Single); // "Game"是你的Scene名
```

### delegate语法
定义函数体
```c#
public delegate void OnCallback();
```
函数变量
```c#
public OnCallback callback;
```
