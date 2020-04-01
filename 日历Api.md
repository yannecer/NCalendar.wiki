## 月日历MonthCalendar、周日历WeekCalendar

```
//设置选中模式   SINGLE_DEFAULT_CHECKED-单个 默认每页选中  默认模式 每页都会有一个选中
                SINGLE_DEFAULT_UNCHECKED-单个 默认不选中 点击、跳转选中
                MULTIPLE-多选
void setCheckMode(CheckModel checkModel);

//多选个数和模式  多选个数，多选模式 FULL_CLEAR-超过清除所有
                                   FULL_REMOVE_FIRST-超过清除第一个
void setMultipleCount(int multipleCount, MultipleCountModel multipleCountModel);

```