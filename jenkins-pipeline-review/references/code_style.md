# Groovy Pipeline Code Style

## 命名规范

- **变量/函数命名**

  采用小驼峰(getUserName), 禁止拼音与无意义缩写.

  如: `def selectedNode = ''`

- **类/结构体/对象命名**

  采用大驼峰(UserService), 名词或名词短语.

  如: `def Display = new org.common.util.display()` 

- **常量/环境变量**

  全大写+下划线(PYTHON_INTERPRETER).

  如: `env.TRIGGER_USER = "Timer"` `def GITLAB_TOKEN = ""`

- **Pipeline参数**

  蛇形 (agent_tag), 一定是名词短语, 确保有一条下划线.

  如: 定义 `string(name: 'agent_tag', defaultValue: 'Build', description: '执行 Agent 的 Tag/Name')` 使用 `params.agent_tag`

- **阶段命名**

  动词+对象, 短语格式.

  如: `Editor Build` `SCM Control: Git` `Backup`

## 格式规范

- 缩进与换行

  4 空格, 严禁空格和制表混用.

  ```groovy
agent {
	label 'master'
}
  ```

  块严格对齐 (stage/steps/script/... ).

  ```groovy
stage('Identify Trigger') {
    steps {
        script {  
            // 判断触发类型
            if (causeDescription.contains("Started by user")) {
                // 人工触发 - 提取用户名
                def matcher = causeDescription =~ /Started by user (.+)/
                if (matcher) {
                    env.TRIGGER_USER = matcher[0][1]
                }
            } else {
                env.TRIGGER_USER = "System"
            }
            
            echo "最终触发者: ${env.TRIGGER_USER}"
        }
    }
}
  ```

  单行最长不应该超过120字符, 但也要分情况区分: parameters块强制每个参数定义都是单行; build job内的parameters列表也保持单行;

  ```groovy
// 最好保持对齐
// parameters块
separator(name: '', sectionHeader: 'Fin-Cook Tasks | 构建后配置', separatorStyle: separator_style, sectionHeaderStyle: fct_separator_style)
string(			    name: 'saveTo',				     description: '构建产物保存路径 (网络共享路径)',	  defaultValue: '\\\\cnshaw2625\\Project-custom')
booleanParam(	  name: 'revertWorkspace',	 description: '是否重置工作区',					          defaultValue: true)
// build job
build job: "init check", parameters: [
    string(name: 'agent_tag', 		     value: "${env.agent}"),
    string(name: 'build_info', 			     value: "Launch by ${currentBuild.fullDisplayName}"),
    string(name: 'workspace_path', 	 value: "D:\\Playground"),
], wait: true
  ```

- 空行与分段

  不同功能区之间适当添加空行保证可读性.

  如: option到stages之间有个空行

- 导入/引用顺序

 `import` 和直接 `new class()` 的操作应该按照字母表来排序.

## 注释规范

- 文件头注释

  Pipeline文件头注释如下:

  ```groovy
// Job Name: xxxxx (通常是filenameNoExtension)
// View: XXXX
// 
  ```

  ShareLib文件头注释如下:

  ```groovy
// Usage: new org.common.xxxx.xxxx()
// Docs: xxxxxx
  ```

- 函数

 直接在函数头写明:

  ```groovy
// Info: XXXXXX
// Params: ...
//   a1: xxxx
//   b2: xxxx
  ```

- 行内注释

- TODO/FIXME 标记

  TODO 和 FIXME 尽量使用项目中sharelib定义的函数, 因为他们可以直接造成Pipeline Panic, 但如果没有相关函数, 则使用一个醒目的注释标记来代替吧.
