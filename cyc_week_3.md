#### 任务：
- 选择两个时间序列模型进行研究
- 阅读、调试代码，查阅相关资料

#### 输出：
- 时间序列模型的流程图、文字描述、效果图

---

// TODO:

选择时间序列预测模型：
- OlympicModel
  选择理由：窗口模型，可设参数较多，便于反复测试研究和改造。
- DoubleExponentialSmoothingModel
  选择理由：平滑模型，算法结构简单，（由算法说明）对不同变化趋势数据匹配性良好。
选择异常检测模型：
- AdaptiveKernelDensityChangePointDetector
  选择理由：可设参数较多，便于反复测试研究和改造。
- KSigmaModel
  选择理由：经典K-sigma模型，适用面广，便于学习。