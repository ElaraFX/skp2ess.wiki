# 单位
1. sketch up 毫米  
2. 3ds max 显示和比例都用 毫米  

# 中心点
1. 原点位于模型的左上角  

# ESS 导出
1. 3dsmax 指定工程路径
2. 贴图路径相对于工程路径
3. 使用Asset Tracking指定贴图路径
4. 原点位于模型的左上角  
5. 勾选"Use Relative Path

工程路径： "D:/工程01"  
贴图路径： "D:/工程01/沙发01/贴图01.jpg"  
texture_searchpath：D:/工程01/  

# 家具ESS路径：
1. Skp中每个家具模型做成一个单独的Component， Component的definition的字典“info”中的“render_path”字段給出ess完整路径名。
比如”./model/sofa/A01.ess”。  
2. 用Ruby API可以按照如下方法设置该参数：  
component.definition.set_attribute(“info”, “render_path”, “D:/test/test_path”)  

# 墙体材质命名:
Skp中的墙体材质和贴图可以分开，贴图为skp中正常贴图，而材质则体现了除开贴图以外的其他属性，如反射率，反射模糊度，菲涅尔系数等。我们预设了一部分材质（在他们那边被称为渲染分类），放于客户端程序运行目录，要使用预设材质，只需要把material name改为相应的预设材质名。

# 墙体纹理路径:
Skp中每一面墙做成一个group，group内部即是墙面，墙体的纹理完整路径写到group的字典“info”中的“render_path”字段。用Ruby API可以按照如下方法设置该参数：
group.definition.set_attribute(“info”, “render_path”, “D:/test/test_path”) 
注意：设置了不同纹理路径的material在skp中务必不要同名(skp中的material name相同)
设置了纹理的material在skp中最好也有对应的texture(不然uv_tiles信息拿不到)

# 日景
1. exposure  
exposure_value = 0.5  
exposure_whitepoint = 6500.0  

2. hdr  
outputAmount = 100  

3. sun  
intensity = 94.24778  
color = 0.94902 0.776471 0.619608  

4. area light  
intensity = 30  

5. ies  
intensity = 9600 lm  

# 夜景

1. exposure  
exposure_value = -0.5  
exposure_highlight = 0.1  
exposure_shadow = 0.4  
exposure_saturation = 1.3  
exposure_whitepoint = 6000.0  
display_gamma = 2.596  

2. hdr  
outputAmount = 20  

3. sun  
intensity = 0

4. area light  
intensity = 30  

5. ies  
intensity = 9600 lm  

# 服务器路径设置

1. 设置skp内置贴图路径  
-texture_searchpath 

2. 设置精模路径  
-scene_searchpath
  
3. 设置精模贴图路径  
-texture_searchpath  