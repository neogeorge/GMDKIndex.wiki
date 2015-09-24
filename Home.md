(１)、陽遁局，冬至甲子時到癸酉時為陽一局，接下來則為陽二局，陽局順行1234567891...，直到靠近芒種的癸亥日終止。
冬至甲子時陽一局，小寒甲子時陽二局，大寒甲子時陽三局。
立春甲子時陽八局，雨水甲子時陽九局，驚蟄甲子時陽一局。
春分甲子時陽三局，清明甲子時陽四局，穀雨甲子時陽五局。
立夏甲子時陽四局，小滿甲子時陽五局，芒種甲子時陽六局。

　　(２)、陰遁局，夏至甲子時到癸酉時為陰九局，接下來則為陰八局，陰局逆行987654321987...，直到靠近大雪的癸亥日終止。
夏至甲子時陰九局，小暑甲子時陰八局，大暑甲子時陰七局。
立秋甲子時陰二局，處暑甲子時陰一局，白露甲子時陰九局。
秋分甲子時陰七局，寒露甲子時陰六局，霜降甲子時陰五局。
立冬甲子時陰六局，小雪甲子時陰五局，大雪甲子時陰四局。

@model FL.Class.EightTextClass

@{
    ViewBag.Title = "奇門遁甲";
    Layout = "~/Views/Shared/_Layout.cshtml";
}

<script type="text/javascript">
    $(function () {
        //月下拉選單變更事件
        $('#ddlMonth').change(function () {
            $.ajax({
                url: '@Url.Action("GetDayListItem", "EightText")' + '?year=' + $('#ddlYear').val() + '&month=' + $(this).val(),
                type: 'GET',
                dataType: 'json',
                success: SetValue
            });
        });
        //重新輸入資料按鈕事件
        $('#ResetBtn').click(function () {
            $('#divPanel1').show();
            $('#divPanel2').hide();
        });
        //所求下拉選單變更事件
        $('#ddlAsk').change(function () {
            showProgressBar();
            $('#mode').val('2');
            $('form#formPost').submit();
        });
        //宮位按鈕事件
        $('td[id^="td"]').click(function () {
            GetPopup(this);
        });
        //吉方按鈕事件
        $('a[id^="ad"]').click(function () {
            GetPopup(this);
        });
    });
    //月下拉選單變更連動日下拉選單值
    function SetValue(data) {
        $('#ddlDay').empty();
        for (var i = 0; i < data.length; i++) {
            $('#ddlDay').append(
                $('<option></option>').attr('value', data[i].Value).text(data[i].Text)
            );
        }
    }
    //宮位明細彈跳視窗事件
    function GetPopup(obj) {
        var id = $(obj).attr('id');
        id = id.substring(2, 3);
        //宮位
        var currentPalace = $('#LabelPalace' + id).text();
        $('#LabelPalaceHeader').text(currentPalace + '宮');
        //地盤
        var currentDPlate = $('#LabelDPlate' + id).text();
        $('#LabelDPlateBody').text(currentDPlate);
        //八神
        var currentEightGod = $('#hfEightGod' + id).val();
        $('#LabelEightGodBody').text(currentEightGod);
        //天盤
        var currentTPlate = $('#LabelTPlate' + id).text();
        $('#LabelTPlateBody').text(currentTPlate);
        //八門
        var currentEightDoor = $('#LabelEightDoor' + id).text();
        $('#LabelEightDoorBody').text(currentEightDoor + '門');
        //九星
        var cureentNineStar = $('#LabelNineStar' + id).text();
        $('#LabelNineStarBody').text('天' + cureentNineStar);
        //方位
        var currentDefaultPosition = $('#hfDefaultPosition' + id).val();
        $('#LabelDefaultPositionBody').text(currentDefaultPosition);
        //吉神
        var currentGMDKGoodGod = $('#hfGMDKGoodGod' + id).val().substring(0, $('#hfGMDKGoodGod' + id).val().length - 1);

        if (currentGMDKGoodGod == '')
            currentGMDKGoodGod = '無';

        $('#LabelGMDKGoodGodBody').text(currentGMDKGoodGod);
        //兇神
        var currentGMDKBadGod = $('#hfGMDKBadGod' + id).val().substring(0, $('#hfGMDKBadGod' + id).val().length - 1);

        if (currentGMDKBadGod == '')
            currentGMDKBadGod = '無';

        $('#LabelGMDKBadGodBody').text(currentGMDKBadGod);
    }
    //送出按鈕事件
    function RunClick() {
        $('#mode').val('1');
        $('#ddlAsk').val('1');
        showProgressBar();
    }
    //所求下拉選單變更後Keep吉方tab顯示
    function RunAsk() {
        $('.nav-tabs li a').attr('aria-expanded', 'false');
        $('.nav-tabs li a').eq(1).attr('aria-expanded', 'true');
        $('.nav-tabs li').removeClass('active');
        $('.nav-tabs li').eq(1).addClass('active');
        $('.tab-pane').removeClass('active');
        $('.tab-pane').eq(1).addClass('active');
    }
</script>

@using (Html.BeginForm("Index", "GMDK", new { }, FormMethod.Post, new { @id = "formPost", @class = "form-horizontal", role = "form" }))
{
    <div id="divPanel1">
        <div class="col-lg-12">
            <div class="row container-fluid" style="margin-top: 55px;">
                <h3 class="page-header" style="margin: 0; margin-top: 10px; margin-bottom: 10px;">奇門遁甲 </h3>
            </div>
        </div>

        <div class="container-fluid">
            <div class="form-group ">
                <label class="col-sm-2 control-label">遁局</label>
                <div class="col-sm-10">
                    <table>
                        <tr>
                            <td>
                                @Html.DropDownList("ddlYinYang", ViewBag.ddlYinYang != null ? (ViewBag.ddlYinYang as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "col-sm-2 form-control" })
                            </td>
                            <td>
                                <div class="col-sm-1" style="text-align: center; margin: 1px 0 1px 0;"></div>
                            </td>
                            <td>
                                @Html.DropDownList("ddlBureauNumber", ViewBag.ddlBureauNumber != null ? (ViewBag.ddlBureauNumber as List<SelectListItem>) : new List<SelectListItem>(), new { @class = " col-sm-2 form-control" })
                            </td>
                            <td>
                                &nbsp;局
                            </td>
                        </tr>
                    </table>
                </div>
            </div>
            <div class="form-group">
                <label for="inputPassword3" class="col-sm-2 control-label">年</label>
                <div class="col-sm-10">
                    @Html.DropDownList("ddlYear", ViewBag.ddlYear != null ? (ViewBag.ddlYear as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control", @style = "width:165px;" })
                </div>
            </div>
            <div class="form-group">
                <label class="col-sm-2 control-label">月</label>
                <div class="col-sm-10">
                    @Html.DropDownList("ddlMonth", ViewBag.ddlMonth != null ? (ViewBag.ddlMonth as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control", @style = "width:165px;" })
                </div>
            </div>
            <div class="form-group">
                <label class="col-sm-2 control-label">日</label>
                <div class="col-sm-10">
                    @Html.DropDownList("ddlDay", ViewBag.ddlDay != null ? (ViewBag.ddlDay as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control", @style = "width:165px;" })
                </div>
            </div>
            <div class="form-group">
                <label class="col-sm-2 control-label">時間</label>
                <div class="col-sm-10">
                    <table>
                        <tr>
                            <td>
                                @Html.DropDownList("ddlHour", ViewBag.ddlHour != null ? (ViewBag.ddlHour as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
                            </td>
                            <td>
                                <div class="col-sm-1" style="text-align: center; margin: 5px 0 5px 0;">:</div>
                            </td>
                            <td>
                                @Html.DropDownList("ddlMinute", ViewBag.ddlMinute != null ? (ViewBag.ddlMinute as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control" })
                            </td>
                        </tr>
                    </table>
                </div>
            </div>
            <div class="form-group">
                <div class="col-sm-offset-2 col-sm-10">
                    <button type="submit" class="btn btn-primary" onclick="RunClick();">送出</button>
                </div>
            </div>
        </div>
        <br />
    </div>

    <div id="divPanel2" style="display: none; margin-top: 55px;">
        <ul class="nav nav-tabs" style="font-weight: bold;">
            <li class="active">
                <a href="#tab1" data-toggle="tab">基本盤</a>
            </li>
            <li>
                <a href="#tab2" data-toggle="tab">吉方</a>
            </li>
        </ul>

        <div class="tab-content">
            <div class="tab-pane container-fluid active" id="tab1">
                @Html.Raw("<label class='control-label' style='font-size:14px;'>" + (Model.ddlYinYang == "1" ? "陽" : "陰") + (Model.ddlBureauNumber ?? string.Empty) + "局</label>")
                @Html.Label("CustData", Model.CustData ?? string.Empty, new { @class = "control-label", @style = "font-size:14px;" })
                <input type="button" id="ResetBtn" value="重新輸入資料" style="margin-top: 5px;" />
                <h3>四柱</h3>
                <div>
                    <table class="table" border="1" style="border-color: black;">
                        <tr>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">時</h4>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">日</h4>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">月</h4>
                            </td>
                            <td style="border-color: black; text-align: center;">
                                <h4 style="font-weight: bold;">年</h4>
                            </td>
                        </tr>
                        <tr>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE7 ?? string.Empty) + "<br /><br />" + (Model.LabelE8 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE5 ?? string.Empty) + "<br /><br />" + (Model.LabelE6 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE3 ?? string.Empty) + "<br /><br />" + (Model.LabelE4 ?? string.Empty) + "</label>")
                            </td>
                            <td style="border-color: black; text-align: center;">
                                @Html.Raw("<label class='control-label'>" + (Model.LabelE1 ?? string.Empty) + "<br /><br />" + (Model.LabelE2 ?? string.Empty) + "</label>")
                            </td>
                        </tr>
                    </table>
                </div>
                <h3>時盤</h3>
                @Html.Raw("<label class='control-label' style='font-size:16px;'>旬:甲" + (Model.LabelTenDay ?? string.Empty) + "</label>")
                @Html.Raw("<label class='control-label' style='font-size:16px;'>, 符首:" + (Model.LabelFuFirst ?? string.Empty) + "</label>")<br />
                @Html.Raw("<label class='control-label' style='font-size:16px;'>直使:" + (Model.LabelZhiShi ?? string.Empty) + "</label>")
                @Html.Raw("<label class='control-label' style='font-size:16px;'>, 直符:" + (Model.LabelZhiFu ?? string.Empty) + "</label>")<br />
                @Html.Raw((!string.IsNullOrEmpty(Model.LabelGMDKGoodGodOther)) ? "<label class='control-label' style='font-size:16px;'>※" + Model.LabelGMDKGoodGodOther.Substring(0, Model.LabelGMDKGoodGodOther.Length - 1) + "</label>" : "")
                @Html.Raw((!string.IsNullOrEmpty(Model.LabelGMDKBadGodOther)) ? "<label class='control-label' style='font-size:16px;'>※" + Model.LabelGMDKBadGodOther.Substring(0, Model.LabelGMDKBadGodOther.Length - 1) + "</label>" : "")
                <div>
                    <table class="table" border="1" style="border-color: black;">
                        <tr>
                            <td style="border-color: black; text-align: center;"></td>
                            <td style="border-color: black; text-align: center;">東南方</td>
                            <td style="border-color: black; text-align: center;">南方</td>
                            <td style="border-color: black; text-align: center;">西南方</td>
                            <td style="border-color: black; text-align: center;"></td>
                        </tr>
                        <tr>
                            <td style="border-color: black; text-align: center;"></td>
                            <!-------------------- 四 -------------------->
                            <td style="border-color: black; text-align: center;cursor:pointer;" data-toggle="modal" data-target="#myModal" id="td4">
                                <table style="width: 100%">
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightGod4", !string.IsNullOrEmpty(Model.LabelEightGod4) ? Model.LabelEightGod4.Substring(1, 1) : string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                            <input type="hidden" id="hfEightGod4" value="@(Model.LabelEightGod4 ?? string.Empty)" />
                                        </td>
                                        <td>
                                            @Html.Label("LabelTPlate4", Model.LabelTPlate4 ?? string.Empty, new { @id = "LabelTPlate4", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelTPlate4) && Model.LabelTPlate4.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            <label class="control-label" style="font-weight: normal;" id="LabelPalace4">巽</label>
                                            <input type="hidden" id="hfGMDKGoodGod4" value="@(Model.LabelGMDKGoodGod4 ?? string.Empty)" />
                                            <input type="hidden" id="hfGMDKBadGod4" value="@(Model.LabelGMDKBadGod4 ?? string.Empty)" />
                                            <input type="hidden" id="hfDefaultPosition4" value="東南方" />
                                        </td>
                                    </tr>
                                    <tr>
                                        <td></td>
                                        <td>
                                            @*<div>杜</div>*@
                                            <label class="control-label" style="visibility: hidden;">
                                                無<br />
                                                無
                                            </label>

                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightDoor4", Model.LabelEightDoor4 ?? string.Empty, new { @id = "LabelEightDoor4", @class = "control-label" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelDPlate4", Model.LabelDPlate4 ?? string.Empty, new { @id = "LabelDPlate4", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelDPlate4) && Model.LabelDPlate4.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelNineStar4", Model.LabelNineStar4 ?? string.Empty, new { @id = "LabelNineStar4", @class = "control-label", @style = "font-weight: normal;" })
                                        </td>
                                    </tr>
                                </table>
                            </td>
                            <!-------------------- 九 -------------------->
                            <td style="border-color: black; text-align: center;cursor:pointer;" data-toggle="modal" data-target="#myModal" id="td9">
                                <table style="width: 100%">
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightGod9", !string.IsNullOrEmpty(Model.LabelEightGod9) ? Model.LabelEightGod9.Substring(1, 1) : string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                            <input type="hidden" id="hfEightGod9" value="@(Model.LabelEightGod9 ?? string.Empty)" />
                                        </td>
                                        <td>
                                            @Html.Label("LabelTPlate9", Model.LabelTPlate9 ?? string.Empty, new { @id = "LabelTPlate9", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelTPlate9) && Model.LabelTPlate9.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            <label class="control-label" style="font-weight: normal;" id="LabelPalace9">離</label>
                                            <input type="hidden" id="hfGMDKGoodGod9" value="@(Model.LabelGMDKGoodGod9 ?? string.Empty)" />
                                            <input type="hidden" id="hfGMDKBadGod9" value="@(Model.LabelGMDKBadGod9 ?? string.Empty)" />
                                            <input type="hidden" id="hfDefaultPosition9" value="南方" />
                                        </td>
                                    </tr>
                                    <tr>
                                        <td></td>
                                        <td>
                                            @*<div>景</div>*@
                                            <label class="control-label" style="visibility: hidden;">
                                                無<br />
                                                無
                                            </label>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightDoor9", Model.LabelEightDoor9 ?? string.Empty, new { @id = "LabelEightDoor9", @class = "control-label" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelDPlate9", Model.LabelDPlate9 ?? string.Empty, new { @id = "LabelDPlate9", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelDPlate9) && Model.LabelDPlate9.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelNineStar9", Model.LabelNineStar9 ?? string.Empty, new { @id = "LabelNineStar9", @class = "control-label", @style = "font-weight: normal;" })
                                        </td>
                                    </tr>
                                </table>
                            </td>
                            <!-------------------- 二 -------------------->
                            <td style="border-color: black; text-align: center;cursor:pointer;" data-toggle="modal" data-target="#myModal" id="td2">
                                <table style="width: 100%">
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightGod2", !string.IsNullOrEmpty(Model.LabelEightGod2) ? Model.LabelEightGod2.Substring(1, 1) : string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                            <input type="hidden" id="hfEightGod2" value="@(Model.LabelEightGod2 ?? string.Empty)" />
                                        </td>
                                        <td>
                                            @Html.Label("LabelTPlate2", Model.LabelTPlate2 ?? string.Empty, new { @id = "LabelTPlate2", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelTPlate2) && Model.LabelTPlate2.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            <label class="control-label" style="font-weight: normal;" id="LabelPalace2">坤</label>
                                            <input type="hidden" id="hfGMDKGoodGod2" value="@(Model.LabelGMDKGoodGod2 ?? string.Empty)" />
                                            <input type="hidden" id="hfGMDKBadGod2" value="@(Model.LabelGMDKBadGod2 ?? string.Empty)" />
                                            <input type="hidden" id="hfDefaultPosition2" value="西南方" />
                                        </td>
                                    </tr>
                                    <tr>
                                        <td></td>
                                        <td>
                                            @*<div>死</div>*@
                                            <label class="control-label" style="visibility: hidden;">
                                                無<br />
                                                無
                                            </label>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightDoor2", Model.LabelEightDoor2 ?? string.Empty, new { @id = "LabelEightDoor2", @class = "control-label" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelDPlate2", Model.LabelDPlate2 ?? string.Empty, new { @id = "LabelDPlate2", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelDPlate2) && Model.LabelDPlate2.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelNineStar2", Model.LabelNineStar2 ?? string.Empty, new { @id = "LabelNineStar2", @class = "control-label", @style = "font-weight: normal;" })
                                        </td>
                                    </tr>
                                </table>
                            </td>
                            <td style="border-color: black; text-align: center;"></td>
                        </tr>
                        <tr>
                            <td style="border-color: black; text-align: center; vertical-align: middle;">
                                東<br />
                                方
                            </td>
                            <!-------------------- 三 -------------------->
                            <td style="border-color: black; text-align: center;cursor:pointer;" data-toggle="modal" data-target="#myModal" id="td3">
                                <table style="width: 100%">
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightGod3", !string.IsNullOrEmpty(Model.LabelEightGod3) ? Model.LabelEightGod3.Substring(1, 1) : string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                            <input type="hidden" id="hfEightGod3" value="@(Model.LabelEightGod3 ?? string.Empty)" />
                                        </td>
                                        <td>
                                            @Html.Label("LabelTPlate3", Model.LabelTPlate3 ?? string.Empty, new { @id = "LabelTPlate3", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelTPlate3) && Model.LabelTPlate3.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            <label class="control-label" style="font-weight: normal;" id="LabelPalace3">震</label>
                                            <input type="hidden" id="hfGMDKGoodGod3" value="@(Model.LabelGMDKGoodGod3 ?? string.Empty)" />
                                            <input type="hidden" id="hfGMDKBadGod3" value="@(Model.LabelGMDKBadGod3 ?? string.Empty)" />
                                            <input type="hidden" id="hfDefaultPosition3" value="東方" />
                                        </td>
                                    </tr>
                                    <tr>
                                        <td></td>
                                        <td>
                                            @*<div>傷</div>*@
                                            <label class="control-label" style="visibility: hidden;">
                                                無<br />
                                                無
                                            </label>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightDoor3", Model.LabelEightDoor3 ?? string.Empty, new { @id = "LabelEightDoor3", @class = "control-label" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelDPlate3", Model.LabelDPlate3 ?? string.Empty, new { @id = "LabelDPlate3", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelDPlate3) && Model.LabelDPlate3.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelNineStar3", Model.LabelNineStar3 ?? string.Empty, new { @id = "LabelNineStar3", @class = "control-label", @style = "font-weight: normal;" })
                                        </td>
                                    </tr>
                                </table>
                            </td>
                            <!-------------------- 五 -------------------->
                            <td style="border-color: black; text-align: center;">
                                <table style="width: 100%">

                                    <tr>
                                        <td>
                                            @Html.Raw("<label class='control-label' style='font-size:12px;text-align:center;'>符<br />:<br />" + (!string.IsNullOrEmpty(Model.LabelZhiFu) ? Model.LabelZhiFu.Substring(0, 1) + "<br />" + Model.LabelZhiFu.Substring(1, 1) : string.Empty) + "</label>")
                                        </td>
                                        <td>
                                            @Html.Raw("<label class='control-label' style='font-size:12px;text-align:center;'>使<br />:<br />" + (!string.IsNullOrEmpty(Model.LabelZhiShi) ? Model.LabelZhiShi.Substring(0, 1) + "<br />" + Model.LabelZhiShi.Substring(1, 1) : string.Empty) + "</label>")
                                        </td>
                                        <td colspan="2">
                                            @Html.Raw("<label class='control-label' style='font-size:12px;text-align:center;'>符<br />首<br />:<br />" + (Model.LabelFuFirst ?? string.Empty) + "</label>")
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>
                                            <label class="control-label">中</label>
                                        </td>
                                        <td>
                                            @Html.Label("LabelDPlate5", Model.LabelDPlate5 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                        </td>
                                        <td>
                                            <label class="control-label" style="font-weight: normal;">禽</label>
                                        </td>
                                    </tr>
                                </table>
                            </td>
                            <!-------------------- 七 -------------------->
                            <td style="border-color: black; text-align: center;cursor:pointer;" data-toggle="modal" data-target="#myModal" id="td7">
                                <table style="width: 100%">
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightGod7", !string.IsNullOrEmpty(Model.LabelEightGod7) ? Model.LabelEightGod7.Substring(1, 1) : string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                            <input type="hidden" id="hfEightGod7" value="@(Model.LabelEightGod7 ?? string.Empty)" />
                                        </td>
                                        <td>
                                            @Html.Label("LabelTPlate7", Model.LabelTPlate7 ?? string.Empty, new { @id = "LabelTPlate7", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelTPlate7) && Model.LabelTPlate7.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            <label class="control-label" style="font-weight: normal;" id="LabelPalace7">兌</label>
                                            <input type="hidden" id="hfGMDKGoodGod7" value="@(Model.LabelGMDKGoodGod7 ?? string.Empty)" />
                                            <input type="hidden" id="hfGMDKBadGod7" value="@(Model.LabelGMDKBadGod7 ?? string.Empty)" />
                                            <input type="hidden" id="hfDefaultPosition7" value="西方" />
                                        </td>
                                    </tr>
                                    <tr>
                                        <td></td>
                                        <td>
                                            @*<div>驚</div>*@
                                            <label class="control-label" style="visibility: hidden;">
                                                無<br />
                                                無
                                            </label>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightDoor7", Model.LabelEightDoor7 ?? string.Empty, new { @id = "LabelEightDoor7", @class = "control-label" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelDPlate7", Model.LabelDPlate7 ?? string.Empty, new { @id = "LabelDPlate7", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelDPlate7) && Model.LabelDPlate7.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelNineStar7", Model.LabelNineStar7 ?? string.Empty, new { @id = "LabelNineStar7", @class = "control-label", @style = "font-weight: normal;" })
                                        </td>
                                    </tr>
                                </table>
                            </td>
                            <td style="border-color: black; text-align: center; vertical-align: middle;">
                                西<br />
                                方
                            </td>
                        </tr>
                        <tr>
                            <td style="border-color: black; text-align: center;"></td>
                            <!-------------------- 八 -------------------->
                            <td style="border-color: black; text-align: center;cursor:pointer;" data-toggle="modal" data-target="#myModal" id="td8">
                                <table style="width: 100%">
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightGod8", !string.IsNullOrEmpty(Model.LabelEightGod8) ? Model.LabelEightGod8.Substring(1, 1) : string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                            <input type="hidden" id="hfEightGod8" value="@(Model.LabelEightGod8 ?? string.Empty)" />
                                        </td>
                                        <td>
                                            @Html.Label("LabelTPlate8", Model.LabelTPlate8 ?? string.Empty, new { @id = "LabelTPlate8", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelTPlate8) && Model.LabelTPlate8.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            <label class="control-label" style="font-weight: normal;" id="LabelPalace8">艮</label>
                                            <input type="hidden" id="hfGMDKGoodGod8" value="@(Model.LabelGMDKGoodGod8 ?? string.Empty)" />
                                            <input type="hidden" id="hfGMDKBadGod8" value="@(Model.LabelGMDKBadGod8 ?? string.Empty)" />
                                            <input type="hidden" id="hfDefaultPosition8" value="東北方" />
                                        </td>
                                    </tr>
                                    <tr>
                                        <td></td>
                                        <td>
                                            @*<div>生</div>*@
                                            <label class="control-label" style="visibility: hidden;">
                                                無<br />
                                                無
                                            </label>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightDoor8", Model.LabelEightDoor8 ?? string.Empty, new { @id = "LabelEightDoor8", @class = "control-label" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelDPlate8", Model.LabelDPlate8 ?? string.Empty, new { @id = "LabelDPlate8", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelDPlate8) && Model.LabelDPlate8.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelNineStar8", Model.LabelNineStar8 ?? string.Empty, new { @id = "LabelNineStar8", @class = "control-label", @style = "font-weight: normal;" })
                                        </td>
                                    </tr>
                                </table>
                            </td>
                            <!-------------------- 一 -------------------->
                            <td style="border-color: black; text-align: center;cursor:pointer;" data-toggle="modal" data-target="#myModal" id="td1">
                                <table style="width: 100%">
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightGod1", !string.IsNullOrEmpty(Model.LabelEightGod1) ? Model.LabelEightGod1.Substring(1, 1) : string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                            <input type="hidden" id="hfEightGod1" value="@(Model.LabelEightGod1 ?? string.Empty)" />
                                        </td>
                                        <td>
                                            @Html.Label("LabelTPlate1", Model.LabelTPlate1 ?? string.Empty, new { @id = "LabelTPlate1", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelTPlate1) && Model.LabelTPlate1.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            <label class="control-label" style="font-weight: normal;" id="LabelPalace1">坎</label>
                                            <input type="hidden" id="hfGMDKGoodGod1" value="@(Model.LabelGMDKGoodGod1 ?? string.Empty)" />
                                            <input type="hidden" id="hfGMDKBadGod1" value="@(Model.LabelGMDKBadGod1 ?? string.Empty)" />
                                            <input type="hidden" id="hfDefaultPosition1" value="北方" />
                                        </td>
                                    </tr>
                                    <tr>
                                        <td></td>
                                        <td>
                                            @*<div>休</div>*@
                                            <label class="control-label" style="visibility: hidden;">
                                                無<br />
                                                無
                                            </label>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightDoor1", Model.LabelEightDoor1 ?? string.Empty, new { @id = "LabelEightDoor1", @class = "control-label" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelDPlate1", Model.LabelDPlate1 ?? string.Empty, new { @id = "LabelDPlate1", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelDPlate1) && Model.LabelDPlate1.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelNineStar1", Model.LabelNineStar1 ?? string.Empty, new { @id = "LabelNineStar1", @class = "control-label", @style = "font-weight: normal;" })
                                        </td>
                                    </tr>
                                </table>
                            </td>
                            <!-------------------- 六 -------------------->
                            <td style="border-color: black; text-align: center;cursor:pointer;" data-toggle="modal" data-target="#myModal" id="td6">
                                <table style="width: 100%">
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightGod6", !string.IsNullOrEmpty(Model.LabelEightGod6) ? Model.LabelEightGod6.Substring(1, 1) : string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                            <input type="hidden" id="hfEightGod6" value="@(Model.LabelEightGod6 ?? string.Empty)" />
                                        </td>
                                        <td>
                                            @Html.Label("LabelTPlate6", Model.LabelTPlate6 ?? string.Empty, new { @id = "LabelTPlate6", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelTPlate6) && Model.LabelTPlate6.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            <label class="control-label" style="font-weight: normal;" id="LabelPalace6">乾</label>
                                            <input type="hidden" id="hfGMDKGoodGod6" value="@(Model.LabelGMDKGoodGod6 ?? string.Empty)" />
                                            <input type="hidden" id="hfGMDKBadGod6" value="@(Model.LabelGMDKBadGod6 ?? string.Empty)" />
                                            <input type="hidden" id="hfDefaultPosition6" value="西北方" />
                                        </td>
                                    </tr>
                                    <tr>
                                        <td></td>
                                        <td>
                                            @*<div>開</div>*@
                                            <label class="control-label" style="visibility: hidden;">
                                                無<br />
                                                無
                                            </label>
                                        </td>
                                        <td></td>
                                    </tr>
                                    <tr>
                                        <td>
                                            @Html.Label("LabelEightDoor6", Model.LabelEightDoor6 ?? string.Empty, new { @id = "LabelEightDoor6", @class = "control-label" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelDPlate6", Model.LabelDPlate6 ?? string.Empty, new { @id = "LabelDPlate6", @class = "control-label", @style = (!string.IsNullOrEmpty(Model.LabelDPlate6) && Model.LabelDPlate6.Length > 1) ? "font-weight: normal;font-size:12px;" : "font-weight: normal;" })
                                        </td>
                                        <td>
                                            @Html.Label("LabelNineStar6", Model.LabelNineStar6 ?? string.Empty, new { @id = "LabelNineStar6", @class = "control-label", @style = "font-weight: normal;" })
                                        </td>
                                    </tr>
                                </table>
                            </td>
                            <td style="border-color: black; text-align: center;"></td>
                        </tr>
                        <tr>
                            <td style="border-color: black; text-align: center;"></td>
                            <td style="border-color: black; text-align: center;">東北方</td>
                            <td style="border-color: black; text-align: center;">北方</td>
                            <td style="border-color: black; text-align: center;">西北方</td>
                            <td style="border-color: black; text-align: center;"></td>
                        </tr>
                    </table>
                </div>
                <br />
            </div>

            <div class="tab-pane container-fluid" id="tab2">
                <h3 style="display: inline-flex;">所求: &nbsp @Html.DropDownList("ddlAsk", ViewBag.ddlAsk != null ? (ViewBag.ddlAsk as List<SelectListItem>) : new List<SelectListItem>(), new { @class = "form-control", @style = "width:165px;", @onchange = "showProgressBar();" })</h3>
                <table style="font-size: 16px;">
                    <tr>
                        <td style="vertical-align: top;font-weight: bold;width:50px;">
                            吉方&nbsp:&nbsp
                        </td>
                        <td style="padding: 0; vertical-align: inherit;">
                            
                            @{
                                if(!string.IsNullOrEmpty(Model.LabelGoodPosition) && !string.IsNullOrEmpty(Model.LabelGoodPositionText))
                                {
                                    string[] pAry = Model.LabelGoodPosition.Split(',');
                                    string[] pTextAry = Model.LabelGoodPositionText.Split(',');
                                    int pCount = 0;
                                    foreach (var p in pAry)
                                    {
                                        @Html.Raw("<a id='ad" + p + "' style='cursor:pointer;'  data-toggle='modal' data-target='#myModal'>" + pTextAry[pCount] + "</a><br/><br/>");
                                        pCount++;
                                    }
                                }
                            }
                        </td>
                    </tr>
                    <tr>
                        <td style="vertical-align: top;font-weight: bold;width:50px;">
                            備註&nbsp:&nbsp
                        </td>
                        <td style="padding: 0; vertical-align: inherit;">
                            @Html.Raw("<label class='control-label' style='font-weight: normal;font-size:14px;'>" + Model.LabelAskRemark ?? string.Empty +"</label>")
                        </td>
                    </tr>
                </table>
                <br /><br /><br /><br />
            </div>
        </div>
    </div>
    
    <input type="hidden" id="mode" name="mode" />
}

<!-- Modal -->
<div id="myModal" class="modal fade" role="dialog" style="padding-top:65px;">
    <div class="modal-dialog">

        <!-- Modal content-->
        <div class="modal-content">
            <div class="modal-header">
                <button type="button" class="close" data-dismiss="modal">&times;</button>
                <h4 class="modal-title"><label id="LabelPalaceHeader" class="control-label" style="font-size:20px;"></label></h4>
            </div>
            <div class="modal-body">
                八神：<label id="LabelEightGodBody" class="control-label"></label><br />
                天盤：<label id="LabelTPlateBody" class="control-label"></label><br />
                八門：<label id="LabelEightDoorBody" class="control-label"></label><br />
                地盤：<label id="LabelDPlateBody" class="control-label"></label><br />
                九星：<label id="LabelNineStarBody" class="control-label"></label><br />
                方位：<label id="LabelDefaultPositionBody" class="control-label"></label><br />
                吉：<label id="LabelGMDKGoodGodBody" class="control-label"></label><br />
                兇：<label id="LabelGMDKBadGodBody" class="control-label"></label><br />
            </div>
            <div class="modal-footer">
                <button type="button" class="btn btn-default" data-dismiss="modal">關閉</button>
            </div>
        </div>

    </div>
</div>

@Html.Raw(ViewBag.message1)
@Html.Raw(ViewBag.message2)
