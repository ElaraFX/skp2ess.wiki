# 单位
1. sketch up 毫米  
2. 3ds max 显示和比例都用 毫米  

# 中心点
1. 原点位于模型的左上角  

# ESS 导出


# 1.家具ESS路径：
1. Skp中每个家具模型做成一个单独的Component， Component的definition的字典“info”中的“render_path”字段給出ess完整路径名。
比如”./model/sofa/A01.ess”。  
2. 用Ruby API可以按照如下方法设置该参数：  
component.definition.set_attribute(“info”, “render_path”, “D:/test/test_path”)  

建议:”类型_型号”最好对应了你们家具ess在服务器端存放的路径位置，这样我们解析的时候更加方便，比如”ess_sofa_A21”对应服务器存放路径为”./sofa/A21.ess”,否则的话我们还需要一套名字映射规则来找到服务器端ESS的路径。（命名这块还可以再协商）
# 墙体材质命名

Skp中的墙体材质和贴图可以分开，贴图为skp中正常贴图，而材质则体现了除开贴图以外的其他属性，如反射率，反射模糊度，菲涅尔系数等。我们预设了一部分材质，放于客户端程序运行目录，要使用预设材质，只需要把material name改为相应的预设材质名。