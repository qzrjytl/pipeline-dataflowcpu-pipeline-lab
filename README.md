# CPU Pipeline Dataflow Lab

五级流水线CPU设计实验，包含题目二和题目三的完整实现。

## 项目结构

```
pipeline-dataflowcpu-pipeline-lab/
├── README.md
├── lab2/                          # 题目二：高级五级流水线数据流设计
│   ├── rtl/
│   │   ├── alu.v                 # ALU模块
│   │   ├── pipeline_registers.v  # 流水线寄存器(IF/ID, ID/EX, EX/MEM, MEM/WB)
│   │   ├── control_unit.v        # 控制单元
│   │   ├── hazard_detector.v     # 数据冒险检测器
│   │   └── five_stage_pipeline.v # 主流水线模块
│   ├── tb/
│   │   └── tb_five_stage.v       # 测试台
│   ├── docs/
│   │   ├── design.md             # 设计文档
│   │   ├── instructions.md       # 指令编码说明
│   │   └── dataflow.md           # 数据流说明
│   └── sim/
│       └── run_sim.sh            # 仿真脚本
│
└── lab3/                          # 题目三：简化五级流水线数据流测试
    ├── rtl/
    │   └── simple_pipeline.v     # 简化的流水线实现
    ├── tb/
    │   └── tb_simple_pipeline.v  # 简化流水线测试台
    ├── testcases/
    │   ├── testcase1.txt         # 测试用例1
    │   ├── testcase2.txt         # 测试用例2
    │   └── expected_results.txt  # 期望结果
    └── docs/
        └── test_specification.md # 测试规范
```

## 题目二：高级五级流水线数据流设计

### 要求
1. **五级流水线结构**：IF、ID、EX、MEM、WB五个阶段
2. **流水线寄存器**：IF/ID、ID/EX、EX/MEM、MEM/WB
3. **功能单元**：
   - ALU（支持多种操作：NOP、ADD、SUB、LOAD、STORE等）
   - 内存系统（独立的IF和数据内存）
   - 寄存器堆（32个32位寄存器）
4. **数据冒险检测**：检测RAW、WAW、WAR冒险
5. **冒险处理**：插入NOP指令
6. **数据转发**：EX/MEM和MEM/WB阶段的结果转发
7. **控制信号管理**：valid、op_type、rs1、rs2、rd等

### 主要文件
- `rtl/five_stage_pipeline.v` - 完整的5级流水线实现
- `tb/tb_five_stage.v` - 包含多个测试用例
- `rtl/hazard_detector.v` - 数据冒险检测逻辑

## 题目三：简化五级流水线数据流测试

### 测试要求
根据提供的初始寄存器值和操作序列，验证流水线的正确性。

**初始寄存器值：**
- R1: 16'h0004
- R2: 16'h0006
- R3: 16'h1234
- R7: 16'h00FF

**测试序列：**
包含NOP间隔说明、给定的R6操作、ID阶段插入R4、STORE和LOAD操作等。

**验证项：**
- R4、Mem[4]、R5、R6、R0的最终值

### 测试文件
- `testcases/testcase*.txt` - 具体的测试输入
- `tb/tb_simple_pipeline.v` - 简化流水线测试台
- `docs/test_specification.md` - 测试规范详解

## 如何运行

### 仿真
```bash
cd lab2
./sim/run_sim.sh
```

或使用VCS/ModelSim：
```bash
vcs -full64 -v64 rtl/*.v tb/*.v -o sim
./sim
```

## 设计特点

1. **完整的5级流水线**：正确处理所有阶段的指令执行
2. **完善的冒险处理**：自动检测和处理数据冒险
3. **灵活的控制**：支持各种操作类型和控制信号
4. **可扩展性**：易于添加新的指令类型或功能单元
5. **详细的文档**：包含数据流图、时序图和设计说明

## 参考资源

- MIPS五级流水线设计
- 计算机体系结构：数据路径和控制设计
- 流水线冒险和转发机制

## 作者

Generated for CPU Pipeline Dataflow Lab

## 许可证

MIT License
