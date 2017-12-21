
    <html xmlns:th="http://www.thymeleaf.org">
    <head>
        <div th:fragment="header-css">
            <link rel="stylesheet" type="text/css" href="/webjars/bootstrap/3.3.7/css/bootstrap.min.css" />
            <link rel="stylesheet" th:href="@{/css/main.css}" href="../../css/main.css" />
        </div>
    </head>
    <body>
    <div th:fragment="header(active_navbar)">
        <nav class="navbar navbar-inverse">
            <div class="container">
                <div class="collapse navbar-collapse">
                    <ul class="nav navbar-nav">
                        <li th:class="(${active_navbar}=='home')?'active':''"><a th:href="@{/}" th:text="#{nav.home}"></a></li>
                        <li th:class="(${active_navbar}=='manage')?'active':''"><a th:href="@{/manage}" th:text="#{nav.manage}"></a></li>
                        <li th:class="(${active_navbar}=='about')?'active':''"><a th:href="@{/about}" th:text="#{nav.about}"></a></li>
                    </ul>
                </div>
            </div>
        </nav>
    </div>

    </body>
    </html>


    <html xmlns:th="http://www.thymeleaf.org">
    <head>
        <div th:fragment="header-css">
            <link rel="stylesheet" type="text/css" href="/webjars/bootstrap/3.3.7/css/bootstrap.min.css" />
            <link rel="stylesheet" th:href="@{/css/main.css}" href="../../css/main.css" />
            <link rel="stylesheet" th:href="@{/css/jquery-ui.min.css}" href="../../css/jquery-ui.min.css" />
            <link rel="stylesheet" th:href="@{/css/bootstrap-datetimepicker.min.css}" href="../../css/bootstrap-datetimepicker.min.css" />
        </div>
    </head>
    <body>

    </body>
    </html>



    <!DOCTYPE HTML>
    <html xmlns:th="http://www.thymeleaf.org">
    <head>
    <title>ISUP BI</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width,initial-scale=1.0" />

    <div th:replace="fragments/header :: header-css"/>

    </head>
    <body>

        <div class="container">
        <div class="bi_flt">
            <input type="hidden" id="flt_by" th:value="${fltBy}"/>
            <input type="hidden" id="flt_date" th:value="${date}"/>
            <input type="hidden" id="flt_type" th:value="${type}"/>
            <input type="hidden" id="flt_data_range" th:value="${regionCode}"/>
            <input type="hidden" id="flt_domain" th:value="${domain}"/>
            <input type="hidden" id="flt_role" th:value="${role}"/>
            
            <button onclick="exporDetail()" class="btn btn-primary" style="width:8%"><span class="glyphicon glyphicon-download-alt"></span></button>
        </div>
        </div>
        
        <div class="container">
        <div class="col-sm-12 bi_table">
            <table class="table table-striped table-bordered">
                <tr>
                    <th th:text="#{num}"></th>
                    <th th:each="h : ${head}" th:text="${h}"></th>
                </tr>
                <tbody id="detail_tbody">
                <tr th:each="r,rstat : ${dets}">
                    <td th:text="${rstat.index+1}"></td>
                    <td th:text="${r.userName}"></td>

                </tr>
                </tbody>
            </table>
        </div>
        </div>
        
        <div class="container" style="background: #f9f9f9; text-align:center">
            <b th:text="#{total}+':'+${totalCount}+' '+#{each_page}+':20'+' '+#{page_num}+':'"></b>&nbsp;&nbsp;
            <b><a id="page_num_user_act_prev">&lt;&lt;</a>&nbsp;&nbsp;
            <input id="page_num_user_act" value="1" style="width:50px; text-align:center"></input>&nbsp;&nbsp;
            <a id="page_num_user_act_next">&gt;&gt;</a></b>
        </div><br/><br/><br/><br/>

        <div th:replace="fragments/footer :: footer" />
    </body>
    </html>







    <!DOCTYPE HTML>
    <html xmlns:th="http://www.thymeleaf.org">
    <head>
    <title>ISUP BI</title>
    <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width,initial-scale=1.0" />

    <div th:replace="fragments/header :: header-css"/>

    </head>
    <body>

        <div class="container">
        <div class="bi_flt">
            <input type="radio" name="flt_by" id="flt_by_month" th:checked="${fltBy=='0'}"/>
            <label th:text="#{month}"></label>      
            <input type="radio" name="flt_by" id="flt_by_day" th:checked="${fltBy=='2'}"/>
            <label th:text="#{day}"></label>
            &nbsp;&nbsp;
            <label th:text="#{start}"></label>
            <input size="16" type="text" id="flt_start_date" th:value="${startDate}" class="flt_datetime"/>
            <label th:text="#{end}"></label>
            <input size="16" type="text" id="flt_end_date" th:value="${endDate}" class="flt_datetime"/>
            
            <label th:text="#{data_range}"></label>
            <input type="text" id="flt_data_range" th:value="${regionName}" th:attr="data-region-code=${regionCode}"/>
            <label th:text="#{domain}"></label>
            <input type="text" id="flt_domain" th:value="${domainName}" th:attr="data-domain-id=${domain}"/>
            <label th:text="#{role}"></label>
            <input type="text" id="flt_role" th:value="${roleName}" th:attr="data-role-id=${role}"/>
            <br/><br/>
            <button onclick="searchUserActive()" class="btn btn-primary" style="width:8%"><span class="glyphicon glyphicon-search"></span></button>&nbsp;&nbsp;&nbsp;&nbsp;
            <button onclick="exportUserActive()" class="btn btn-default" style="width:8%"><span class="glyphicon glyphicon-download-alt"></span></button>
        </div>
        </div>
        
        <div class="container">
            <div id="chart_pie" class="col-sm-6 bi_chart"></div>
            <div id="chart_line" class="col-sm-6 bi_chart"></div>
            <div id="chart_bar_top" class="col-sm-12 bi_chart_line"></div>
            <div id="chart_line_top" class="col-sm-12 bi_chart_line"></div>
            <div class="col-sm-12 bi_table">
            <table class="table table-bordered">
                <tr>
                    <th th:text="#{num}"></th>
                    <th th:each="h : ${sumTable.head}" th:text="${h}"></th>
                </tr>
                <th:block th:each="r,rstat : ${sumTable.rows}">
                    <tr th:attr="data-region-code=${r.rowLab0}">
                        <td th:text="${rstat.index}" rowspan="3"></td>
                        <td th:text="${r.rowLab1}" rowspan="3"></td>
                        <td th:text="${r.sRowLab[0]}"></td>
                        <td th:each="rl,rlstat : ${r.sRowVal[0]}">
                        <a class="bi-user-act-link" th:text="${rl}" th:attr="data-date=${sumTable.head[rlstat.index+2]}, data-type=${1}"></a>
                        </td>
                        <td th:text="${r.rto[0]}"></td>
                    </tr>
                    <tr th:attr="data-region-code=${r.rowLab0}">
                        <td th:text="${r.sRowLab[1]}"></td>
                        <td th:each="rl,rlstat : ${r.sRowVal[1]}">
                        <a class="bi-user-act-link" th:text="${rl}" th:attr="data-date=${sumTable.head[rlstat.index+2]}, data-type=${2}"></a>
                        </td>
                        <td th:text="${r.rto[1]}"></td>
                    </tr>
                    <tr th:attr="data-region-code=${r.rowLab0}">
                        <td th:text="${r.sRowLab[2]}"></td>
                        <td th:each="rl,rlstat : ${r.sRowVal[2]}">
                        <a class="bi-user-act-link" th:text="${rl}" th:attr="data-date=${sumTable.head[rlstat.index+2]}, data-type=${0}"></a>
                        </td>
                        <td th:text="${r.rto[2]}"></td>
                    </tr>
                </th:block>
            </table>
            </div>
        </div><br/><br/><br/><br/>

        <div th:replace="fragments/footer :: footer" />
    </body>
    <script th:inline="javascript">
        /*<![CDATA[*/
        var regions=/*[[${regions}]]*/ [];
        var domains=/*[[${domains}]]*/ [];
        var roles=/*[[${roles}]]*/ [];
        
        var userActPieTitle=/*[[#{user_act}]]*/ "";
        var userActPie=/*[[${userActPie}]]*/ [];
        
        var userActLineTitle=/*[[#{user_act_trend}]]*/ "";
        var userActLineXAxis=/*[[${userActLineXAxis}]]*/ [];
        var userActLineData=/*[[${userActLineData}]]*/ [];
        
        var userActBarTopTitle=/*[[#{user_act_dist}]]*/ "";
        var userActBarTop=/*[[${userActBarTop}]]*/ {};
        
        var userActLineTopTitle=/*[[#{user_act_dist_trend}]]*/ "";
        var userActLineTop=/*[[${userActLineTop}]]*/ {};
        
        var userActPieImg=echarts.init(document.getElementById("chart_pie")).setOption(getChartPieOpt(userActPieTitle,userActPie));
        var userActLineImg=echarts.init(document.getElementById("chart_line")).setOption(getChartLineOpt(userActLineTitle,userActLineXAxis,userActLineData));
        var userActBarTopImg=echarts.init(document.getElementById("chart_bar_top")).setOption(getChartBarOpt(userActBarTopTitle,userActBarTop.names,userActBarTop.data));
        var userActLineTopImg=echarts.init(document.getElementById("chart_line_top")).setOption(getChartLineOpt(userActLineTopTitle,userActLineXAxis,userActLineTop));

         
        $(".flt_datetime").datetimepicker({format:"yyyy-mm-dd",minView:"month",autoclose:true});
         
        $("#flt_data_range").autocomplete({
            minLength : 0,
            source : regions,
            select : function(event, ui) {
                $(this).val(ui.item.label);
                $(this).attr("data-region-code", ui.item.value);
                event.preventDefault();
            },
            focus: function( event, ui ) {
                $(this).val(ui.item.label);
                $(this).attr("data-region-code", ui.item.value);
                event.preventDefault();
            }
        }).bind('focus', function() {
            $(this).autocomplete("search");
        });
        $("#flt_data_range").keyup(function(){
            if($(this).val()==""){$(this).attr("data-region-code", "");}
        });

        $("#flt_domain").autocomplete({
            minLength : 0,
            source : domains,
            select : function(event, ui) {
                $(this).val(ui.item.label);
                $(this).attr("data-domain-id", ui.item.value);
                event.preventDefault();
            },
            focus: function( event, ui ) {
                $(this).val(ui.item.label);
                $(this).attr("data-domain-id", ui.item.value);
                event.preventDefault();
            }
        }).bind('focus', function() {
            $(this).autocomplete("search");
        });
        $("#flt_domain").keyup(function(){
            if($(this).val()==""){$(this).attr("data-domain-id", "");}
        });

        $("#flt_role").autocomplete({
            minLength : 0,
            source : roles,
            select : function(event, ui) {
                $(this).val(ui.item.label);
                $(this).attr("data-role-id", ui.item.value);
                event.preventDefault();
            },
            focus: function( event, ui ) {
                $(this).val(ui.item.label);
                $(this).attr("data-role-id", ui.item.value);
                event.preventDefault();
            }
        }).bind('focus', function() {
            $(this).autocomplete("search");
        });
        $("#flt_role").keyup(function(){
            if($(this).val()==""){$(this).attr("data-role-id", "");}
        });
        
         
        /*]]>*/
    </script>
    </html>







    //data=[{value:5, name:'访问'},]
    function getChartPieOpt(title,data) {
        var names=[];
        for (var i=0;i<data.length;i++) {
            names.push(data[i].name);
        }
        return {
            title: {
                text: title
            },
            tooltip : {
                trigger: 'item',
                formatter: "{b} : {c} ({d}%)"
            },
            legend: {
                orient: 'horizontal',
                bottom:'bottom',
                data: names
            },
            series : [ {
                type : 'pie',
                radius : '50%',
                center : [ '50%', '50%' ],
                data : data,
                itemStyle : {
                    normal : {
                        label : {
                            show : true,
                            formatter : '{b}\n{c}\n{d}%'
                        },
                        labelLine : {
                            show : true
                        }
                    }
                }
            }
            ],
            color:["#3B93D9","#75C39E","#FAD25F","#9CC875","#F48562"]
     };
    }
    //data=[{data:[1,2,3], name:'访问'},]
    function getChartLineOpt(title,xAxis,data) {
        var names=[];
        for (var i=0;i<data.length;i++) {
            names.push(data[i].name);
            data[i].type='line';
        }
        return {
                title: {
                    text: title
                },
                tooltip: {
                    trigger: 'axis'
                },
                legend: {
                    orient: 'horizontal',
                    bottom:'bottom',
                    data:names
                },
                xAxis: {
                    data: xAxis
                },
                yAxis: {
                    type: 'value'
                },
                series: data,
                color:["#3B93D9","#75C39E","#FAD25F","#9CC875","#F48562"]
            };
    }

    //data=[1,2,3]
    function getChartBarOpt(title,xAxis,data) {
        return {
                title: {
                    text: title
                },
                tooltip: {
                    trigger: 'axis'
                },
                xAxis: {
                    data: xAxis
                },
                yAxis: {
                    type: 'value'
                },
                series: {
                    type:'bar',
                    barWidth: '60%',
                    data:data
                },
                color:["#3B93D9"]
            };
    }

    function searchUserActive(){
        var fltBy=document.getElementById("flt_by_month").checked ? 0:2;
        var startDate=$("#flt_start_date").val();
        var endDate=$("#flt_end_date").val();
        var regionCode=$("#flt_data_range").attr("data-region-code");
        var domain=$("#flt_domain").attr("data-domain-id");
        var role=$("#flt_role").attr("data-role-id");
        
        var url="/apis?fltBy="+fltBy+"&startDate="+startDate+"&endDate="+endDate;
        if(regionCode!=null&&regionCode!='')url+="&regionCode="+regionCode;
        if(domain!=null&&domain!='')url+="&domain="+domain;
        if(role!=null&&role!='')url+="&role="+role;
        
        window.location=url;
    }

    $(document).on('click', ".bi-user-act-link", function() {
        var fltBy=document.getElementById("flt_by_month").checked ? 0:2;
        var regionCode=$(this).closest("tr").attr("data-region-code");
        var date=$(this).attr("data-date");
        var type=$(this).attr("data-type");
        var domain=$("#flt_domain").attr("data-domain-id");
        var role=$("#flt_role").attr("data-role-id");
        
        var url="/apis?date="+date+"&regionCode="+regionCode+"&type="+type+"&fltBy="+fltBy;
        if(domain!=null&&domain!='')url+="&domain="+domain;
        if(role!=null&&role!='')url+="&role="+role;
        window.open(url,"_blank");

    });

    function nvl(str) {
        if(str==null)return "";
        return str;
    }

    $("#page_num_user_act").keyup(function(){
        if(event.keyCode == 13){//回车键
            pageUserActiveDetail();
        }
    });

    $(document).on('click', "#page_num_user_act_prev", function() {
        var page=parseInt($("#page_num_user_act").val());
        if(page<=1)page=1;
        else page-=1;
        $("#page_num_user_act").val(page);
        pageUserActiveDetail();
        
    });

    $(document).on('click', "#page_num_user_act_next", function() {
        var page=parseInt($("#page_num_user_act").val());   
        $("#page_num_user_act").val(page+1);
        pageUserActiveDetail();
        
    });

    function pageUserActiveDetail(){
        var page=parseInt($("#page_num_user_act").val());
        
        var fltBy=$("#flt_by").val();
        var regionCode=$("#flt_data_range").val();
        var date=$("#flt_date").val();
        var type=$("#flt_type").val();
        var domain=$("#flt_domain").val();
        var role=$("#flt_role").val();
        
        $.ajax({
            type : "post",
            url : "/apiPost",
            data : JSON.stringify({fltBy:fltBy, regionCode:regionCode, date:date, type:type, 
                domain:domain, role:role, rowStart:(page-1)*20+1, rowEnd:page*20}),
            async : false,
            dataType : "json",
            contentType: "application/json",
            success : function(data) {
                var trSrc="";
                for (var i=0;i<data.length;i++) {
                    trSrc+=("<tr>"+
                            "<td>"+((page-1)*20+i+1)+"</td>"+
                            "<td>"+nvl(data[i].userName)+"</td>"+
                            "<td>"+nvl(data[i].userAccount)+"</td>"+
                            "<td>"+nvl(data[i].department)+"</td>"+
                            "<td>"+nvl(data[i].role)+"</td>"+
                            "<td>"+nvl(data[i].domainName)+"</td>"+
                            "<td>"+nvl(data[i].userSource)+"</td>"+
                            "<td>"+nvl(data[i].registerTime)+"</td>"+
                            "<td>"+nvl(data[i].loginDay)+"</td>"+
                            "<td>"+nvl(data[i].l1Name)+"</td>"+
                            "<td>"+nvl(data[i].l2Name)+"</td>"+
                            "<td>"+nvl(data[i].l3Name)+"</td>"+
                            "<td>"+nvl(data[i].l4Name)+"</td>"+
                            "<td>"+nvl(data[i].l5Name)+"</td>"+
                            "<td>"+nvl(data[i].loginCountry)+"</td>"+
                            "<td>"+nvl(data[i].previousPeriod)+"</td>"+
                            "<td>"+nvl(data[i].beforePreviousPeriod)+"</td>"+
                            "<td>"+nvl(data[i].addProjectNum)+"</td>"+
                            "<td>"+nvl(data[i].useAppTimes)+"</td>"+
                            "</tr>");
                }
                $("#detail_tbody").html(trSrc);
                
            },
            error : function(data) {
                console.log(data);
                alert("error:"+data);
            }
        });
    }

    function exportDetail(){
        var fltBy=$("#flt_by").val();
        var regionCode=$("#flt_data_range").val();
        var date=$("#flt_date").val();
        var type=$("#flt_type").val();
        var domain=$("#flt_domain").val();
        var role=$("#flt_role").val();
        
        var url="/apis?date="+date+"&regionCode="+regionCode+"&type="+type+"&fltBy="+fltBy;
        if(domain!=null&&domain!='')url+="&domain="+domain;
        if(role!=null&&role!='')url+="&role="+role;
        window.location=url;
    };

