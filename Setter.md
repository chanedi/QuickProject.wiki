
***
# What is it?
根据bean的SimpleName和字段生成创建实例及setter代码。
# How to use
## 对应测试用例
chanedi.generator.CodeGeneratorTest#generateSetter

输入参数：
* bean字段的描述文件路径
* bean的SimpleName

## 示例代码
### generateSetter
```java
CodeGenerator.generateSetter(resourceLoader.getResource("classpath:/source/setterSource").getFile(), "XXXDTO");
```
> CodeGenerator.generateSetter(resourceLoader.getResource("classpath:/source/setterSource").getFile(), "XXXDTO");
***
