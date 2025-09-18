<!--
 * @Author: daidai
 * @Date: 2022-02-28 16:16:42
 * @LastEditors: Please set LastEditors
 * @LastEditTime: 2022-10-25 09:18:22
 * @FilePath: \web-pc\src\pages\big-screen\view\indexs\left-center.vue
-->
<template>
  
  <div class="left-table">
    <div class="filter-container">
      <el-date-picker
        v-model="selectedYearMonth"
        type="date"
        placeholder="选择日期"
        format="YYYY年MM月DD日"
        value-format="YYYY-MM-DD"
        @change="handleYearMonthChange"
      />
    </div>
      <el-table
      v-if="pageflag"
      :data="tableData"
      border
      :stripe="false"
      row-key="id"
      :highlight-current-row="false"
      style="width: 100%; height: 100%"
      :row-style="{height: '50px'}"
      :header-row-style="{height: '50px'}"
      :cell-style="{padding: '5px 0'}"
      :tree-props="{children: 'children'}"
    >
      <el-table-column prop="name1" label="数据指标" align="center" />
      <el-table-column prop="name2" label="人寿" align="center" />
      <el-table-column prop="name3" label="太平洋" align="center" />
      <el-table-column prop="name4" label="国寿财" align="center" />

    </el-table>

    <div v-else class="empty-msg">暂无数据</div>
  </div>
</template>

<script>
import { currentGET } from 'api/modules'
export default {
  data() {
    return {
      options: {},
      countUserNumData: {
        lockNum: 0,
        onlineNum: 0,
        offlineNum: 0,
        totalNum: 0
      },
      pageflag: true,
      timer: null,
      pageflag: true,
      selectedYearMonth: '',
      tableData: [
        
      ],
      originalData: [] // 保存原始数据用于筛选
    };
  },
  created() {
    this.getData()
  },
  mounted() {
  },
  beforeDestroy() {
    this.clearData()

  },
  methods: {
    clearData() {
      if (this.timer) {
        clearInterval(this.timer)
        this.timer = null
      }
    },
    getData() {
      this.pageflag = true

      currentGET('big1').then(res => {
        if (!this.timer) {
          console.log("设备总览", res);
        }
        if (res.success) {
          this.tableData = [
            {
              id: 1,
              name1: '保险公司1',
              name2: 100,
              name3: 200,
              name4: 300,
              date: '2025-09',
              children: [
                {
                  id: 2,
                  name1: '使用性质1',
                  name2: 30,
                  name3: 60,
                  name4: 90,
                  date: '2025-09'
                },
                {
                  id: 3,
                  name1: '使用性质2',
                  name2: 40,
                  name3: 80,
                  name4: 120,
                  date: '2025-09',
                  
                }
              ]
            }
          ];
          this.$nextTick(() => {
            this.init()
          })
        } else {
          this.pageflag = false
          this.$Message({
            text: res.msg,
            type: 'warning'
          })
        }
      })
    },
    
    handleYearMonthChange(val) {
      if (!val) {
        this.tableData = [...this.originalData];
        return;
      }
      this.tableData = this.originalData.filter(item => item.date === val);
    },
    //轮询
    switper() {
      if (this.timer) {
        return
      }
      let looper = (a) => {
        this.getData()
      };
      this.timer = setInterval(looper, this.$store.state.setting.echartsAutoTime);
      let myChart = this.$refs.charts.chart
      myChart.on('mouseover', params => {
        this.clearData()
      });
      myChart.on('mouseout', params => {
        this.timer = setInterval(looper, this.$store.state.setting.echartsAutoTime);
      });
    },
    init() {
      let total = this.countUserNumData.totalNum;
      let colors = ["#ECA444", "#33A1DB", "#56B557"];
      let piedata = {
        name: "用户总览",
        type: "pie",
        radius: ["42%", "65%"],
        avoidLabelOverlap: false,
        itemStyle: {
          borderRadius: 4,
          borderColor: "rgba(0,0,0,0)",
          borderWidth: 2,
        },

        color: colors,
        data: [
          // {
          //   value: 0,
          //   name: "告警",
          //   label: {
          //     shadowColor: colors[0],
          //   },
          // },
          {
            value: this.countUserNumData.lockNum,
            name: "锁定",
            label: {
              shadowColor: colors[0],
            },
          },
          {
            value: this.countUserNumData.onlineNum,
            name: "在线",
            label: {
              shadowColor: colors[2],
            },
          },
          {
            value: this.countUserNumData.offlineNum,
            name: "离线",
            label: {
              shadowColor: colors[1],
            },
          },


        ],
      };
      this.options = {
        title: {
          // zlevel: 0,
          text: ["{value|" + total + "}", "{name|总数}"].join("\n"),
          top: "center",
          left: "center",
          textStyle: {
            rich: {
              value: {
                color: "#ffffff",
                fontSize: 24,
                fontWeight: "bold",
                lineHeight: 20,
              },
              name: {
                color: "#ffffff",
                lineHeight: 20,
              },
            },
          },
        },
        tooltip: {
          trigger: "item",
          backgroundColor: "rgba(0,0,0,.6)",
          borderColor: "rgba(147, 235, 248, .8)",
          textStyle: {
            color: "#FFF",
          },
        },
        legend: {
          show: false,
          top: "5%",
          left: "center",
        },
        series: [
          //展示圆点
          {
            ...piedata,
            tooltip: { show: true },
            label: {
              formatter: "   {b|{b}}   \n   {c|{c}个}   {per|{d}%}  ",
              //   position: "outside",
              rich: {
                b: {
                  color: "#fff",
                  fontSize: 12,
                  lineHeight: 26,
                },
                c: {
                  color: "#31ABE3",
                  fontSize: 14,
                },
                per: {
                  color: "#31ABE3",
                  fontSize: 14,
                },
              },
            },
            labelLine: {
              length: 20, // 第一段线 长度
              length2: 36, // 第二段线 长度
              show: true,
            
            },
              emphasis: {
                show: true,
              },
          },
          {
            ...piedata,
            tooltip: { show: true },
            itemStyle: {},
            label: {
              backgroundColor: "inherit", //圆点颜色，auto：映射的系列色
              height: 0,
              width: 0,
              lineHeight: 0,
              borderRadius: 2.5,
              shadowBlur: 8,
              shadowColor: "auto",
              padding: [2.5, -2.5, 2.5, -2.5],
            },
            labelLine: {
              length: 20, // 第一段线 长度
              length2: 36, // 第二段线 长度
              show: false,
            },
          },
        ],
      };
    },
  },
};
</script>

<style lang="scss" scoped>
  .left-table {
    width: 100%;
    height: 550px;
    padding: 0 10px;
    box-sizing: border-box;
    overflow: hidden;
    display: flex;
    flex-direction: column;
  
  .filter-container {
    margin-bottom: 15px;
    display: flex;
    justify-content: flex-end;
    
    ::v-deep .el-date-picker {
      width: 180px;
      
      .el-input__inner {
        background: rgba(15, 42, 84, 0.5);
        border: 1px solid rgba(49, 171, 227, 0.5);
        color: #31abe3;
        font-size: 14px;
        
        &::placeholder {
          color: rgba(49, 171, 227, 0.7);
        }
      }
      
      .el-input__prefix, .el-input__suffix {
        color: #31abe3;
      }
      
      .el-input__suffix {
        .el-input__icon {
          color: #31abe3;
        }
      }
    }
  }

    ::v-deep .el-table {
      background: transparent;
      border: none;
      flex: 1;
      display: flex;
      flex-direction: column;
      
      .el-table__body-wrapper {
        flex: 1;
        overflow-y: auto;
        
        &::-webkit-scrollbar {
          width: 6px;
          height: 6px;
        }
        
        &::-webkit-scrollbar-thumb {
          background-color: rgba(49, 171, 227, 0.5);
          border-radius: 3px;
        }
        
        &::-webkit-scrollbar-track {
          background-color: rgba(15, 42, 84, 0.2);
        }
      }
      
      &::before, &::after {
        display: none !important;
      }
      
      th {
        background: linear-gradient(to bottom, rgba(15, 42, 84, 0.8), rgba(15, 42, 84, 0.5));
        color: #31abe3;
        font-size: 16px;
        font-weight: bold;
        border-bottom: 1px solid rgba(49, 171, 227, 0.3);
        border-right: none !important;
      }
    
    tr {
      background: rgba(15, 42, 84, 0.2);
      color: #ffffff;
      
      &:hover {
        td {
          background: transparent !important;
        }
      }
      
      &.current-row {
        td {
          background: transparent !important;
        }
      }
    }
    
      td {
        border-bottom: none !important;
        border-right: none !important;
      }
    
    /* 已完全禁用斑马纹效果 */
    
    .el-table__empty-block {
      background: rgba(15, 42, 84, 0.2);
    }
  }

  .empty-msg {
    text-align: center;
    color: #31abe3;
    padding: 20px;
    font-size: 16px;
  }
}
</style>