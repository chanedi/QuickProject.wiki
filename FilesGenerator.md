# What is it?
根据sql生成完整项目代码。
# How to use
## 对应测试用例
chanedi.generator.FilesGeneratorTest#generate
## 配置项
### GlobalConfig
* outProjectPath：生成文件目标文件夹，默认"D:/gen"。
* inputSqlPath：输入的sql所在文件夹，默认"classpath:/sql"。
* tmplPath：输入的文件模板所在文件夹，"classpath:/tmpl/file"。
* javaPackageName = "com.";
* javaPackagePath = "com/";
* typeMatchConfigPath = "classpath:/typeMatch";