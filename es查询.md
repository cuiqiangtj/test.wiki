# 1.带分页表查询及详细查询 
* **term**为严格匹配条件,没有不添加对应代码块

* **wildcard**为模糊匹配条件,没有不添加对应代码块

* **from和size**为分页参数,需自己计算从第几条开始

* **返回中的hits.total是查询总数**

```
get stat-*/_search
{
	"query": {

		"bool": {
			"must": [{
					"match_all": {}
				},
				{
				  "term": {
				    "ip": "192.168.100.1"
				  }
				},
				{
				  "term": {
                                     "shortLink":"asdkjfkasj1dfasdsd"
				  }
				},
				{
					"wildcard": {
					  "openObject": {
					    "value": "*abc*"
					  }
					}
				},
				{
					"wildcard": {
					  "projectName": {
					    "value": "*projectname*"
					  }
					}
				},
				{
					"wildcard": {
					  "openApiName": {
					    "value": "*name*"
					  }
					}
				},
				{
					"range": {
						"@timestamp": {
							"gte": 1577808000000,
							"lte": 1709430399999,
							"format": "epoch_millis"
						}
					}
				}
			],

			"must_not": []
		}
	},
	"from":0,
	"size":20
    
}
```
# 2. 按照查询条件汇总成功、失败、异常的饼图查询 
* **bool**内的条件参考1中的查询条件
```
get stat-*/_search
{
	"query": {

		"bool": {
			"must": [{
					"match_all": {}
				}
			],

			"must_not": []
		}
	},
	"size":0,
	"aggs":{
        "2":{
            "terms":{
                "field":"execStatus",
                "size":5,
                "order":{
                    "_count":"desc"
                }
            }
        }
    }
}
```
# 3.  按照查询条件查询访问时长折线图查询接口（最大最小值和均值三条折线），X轴为日期；只有成功调用才用于统计执行时长 
* **bool**内的条件参考1中的查询条件
* **只有成功调用才用于统计执行时长**:execStatus条件需有

```
get stat-20200827/_search
{
	"query": {

		"bool": {
			"must": [{
					"match_all": {}
				},
				{
				  "term": {
				    "execStatus": "0"
				  }
				}
			],

			"must_not": []
		}
	},
	"size":0,
    "_source":{
        "excludes":[

        ]
    },
    "aggs":{
        "2":{
            "terms":{
                "field":"busDate",
                "size":20,
                "order":{
                    "1":"desc"
                }
            },
            "aggs":{
                "1":{
                    "min":{
                        "field":"execDuration"
                    }
                },
                "2":{
                    "max":{
                        "field":"execDuration"
                    }
                },
                "3":{
                    "avg":{
                        "field":"execDuration"
                    }
                }
            }
        }
    }
}
```
# 4.  按照查询条件查询访问量，X轴为时间，每条折线为一个接口，最多显示20个接口 

* **bool**内的条件参考1中的查询条件
* **agg3**可列出所有接口的(非前20个)的busDate,前台遍历不需要的话可以不用
```
get stat-*/_search
{
	"size": 0,
	"query": {
		"bool": {
			"must": [{
				"match_all": {}
			}],
			"must_not": []
		}
	},
	"_source": {
		"excludes": []
	},
	"aggs": {
		"2": {
			"terms": {
				"field": "openApiName",
				"size": 20,
				"order": {
					"_count": "desc"
				}
			},
			"aggs": {
				"4": {
					"terms": {
						"field": "busDate",
						"size": 50,
						"order": {
							"_count": "desc"
						}
					}
				}
			}
		},
		"3": {
    			"terms": {
    				"field": "busDate",
    				"size": 100,
    			  "order":{
                  "_term": "asc"
             }
    			}
        }
	}
}
```