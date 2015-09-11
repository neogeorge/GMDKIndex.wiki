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

@model EightTextMVC.Models.EightTextModels

@{
    ViewBag.Title = "GMDK";
    Layout = "~/Views/Shared/_Layout3.cshtml";
}

<script type="text/javascript">
    $(function () {
        $('#ResetBtn').click(function () {
            $('#divPanel1').show();
            $('#divPanel2').hide();
        });
    });
</script>

@using (Html.BeginForm("GMDK", "EightText", new { }, FormMethod.Post, new { @class = "form-horizontal", role = "form" }))
{ 
    <div class="container-fluid">
        <div class="row" style="margin-top: 55px;">
            <div class="col-lg-12">
                <h2 class="page-header" style="margin: 0; margin-bottom: 10px;">奇門遁甲</h2>
            </div>
        </div>

        <div id="divPanel1">
            <div class="form-group">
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
                    <button type="submit" class="btn btn-primary" onclick="showProgressBar();">送出</button>
                </div>
            </div>
        </div>

        <div id="divPanel2" style="display:none;">
            @Html.Label("CustData", Model.CustData ?? string.Empty, new { @class = "control-label" })
            <input type="button" id="ResetBtn" value="重新輸入資料" />
            <h3>四柱</h3>
            <div>
                <table class="table" border="1" style="border-color: black;">
                    <tr>
                        <td style="border-color: black; text-align: center;"><h4 style="font-weight:bold;">分</h4></td>
                        <td style="border-color: black; text-align: center;"><h4 style="font-weight:bold;">日</h4></td>
                        <td style="border-color: black; text-align: center;"><h4 style="font-weight:bold;">月</h4></td>
                        <td style="border-color: black; text-align: center;"><h4 style="font-weight:bold;">年</h4></td>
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
            <div>
                <table class="table" border="1" style="border-color: black;">
                    <tr>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">東南方</td>
                        <td style="border-color: black; text-align: center;">南方</td>
                        <td style="border-color: black; text-align: center;">西南方</td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <!-------------------- 四 -------------------->
                        <td style="border-color: black; text-align: center;">
                            <table style="width:100%">
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelTPlate4", Model.LabelTPlate4 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td>六<br />合</td>
                                    <td style="font-weight:bold;"><div>杜</div>
                                        @Html.Label("LabelEightDoor4", Model.LabelEightDoor4 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td>天<br />輔</td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelDPlate4", Model.LabelDPlate4 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>四</td>
                                    <td></td>
                                </tr>
                            </table>
                        </td>
                        <!-------------------- 九 -------------------->
                        <td style="border-color: black; text-align: center;">
                            <table style="width:100%">
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelTPlate9", Model.LabelTPlate9 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td>勾<br />陳</td>
                                    <td style="font-weight:bold;"><div>景</div>
                                        @Html.Label("LabelEightDoor9", Model.LabelEightDoor9 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td>天<br />英</td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelDPlate9", Model.LabelDPlate9 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>九</td>
                                    <td></td>
                                </tr>
                            </table>
                        </td>
                        <!-------------------- 二 -------------------->
                        <td style="border-color: black; text-align: center;">
                            <table style="width:100%">
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelTPlate2", Model.LabelTPlate2 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td>朱<br />雀</td>
                                    <td style="font-weight:bold;"><div>死</div>
                                        @Html.Label("LabelEightDoor2", Model.LabelEightDoor2 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td>天<br />芮</td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelDPlate2", Model.LabelDPlate2 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>二</td>
                                    <td></td>
                                </tr>
                            </table>
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center;">東<br />方</td>
                        <!-------------------- 三 -------------------->
                        <td style="border-color: black; text-align: center;">
                            <table style="width:100%">
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelTPlate3", Model.LabelTPlate3 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td>太<br />陰</td>
                                    <td style="font-weight:bold;"><div>傷</div>
                                        @Html.Label("LabelEightDoor3", Model.LabelEightDoor3 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td>天<br />沖</td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelDPlate3", Model.LabelDPlate3 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>三</td>
                                    <td></td>
                                </tr>
                            </table>
                        </td>
                        <!-------------------- 五 -------------------->
                        <td style="border-color: black; text-align: center;">
                            <table style="width:100%">
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelTPlate5", Model.LabelTPlate5 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td><div style="visibility:hidden;">無<br />無</div></td>
                                    <td style="font-weight:bold;"><div>中<br />宮</div>
                                        @Html.Label("LabelEightDoor5", Model.LabelEightDoor5 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td>天<br />禽</td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelDPlate5", Model.LabelDPlate5 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>五</td>
                                    <td></td>
                                </tr>
                            </table>
                        </td>
                        <!-------------------- 七 -------------------->
                        <td style="border-color: black; text-align: center;">
                            <table style="width:100%">
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelTPlate7", Model.LabelTPlate7 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td>九<br />地</td>
                                    <td style="font-weight:bold;"><div>驚</div>
                                        @Html.Label("LabelEightDoor7", Model.LabelEightDoor7 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td>天<br />柱</td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelDPlate7", Model.LabelDPlate7 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>七</td>
                                    <td></td>
                                </tr>
                            </table>
                        </td>
                        <td style="border-color: black; text-align: center;">西<br />方</td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <!-------------------- 八 -------------------->
                        <td style="border-color: black; text-align: center;">
                            <table style="width:100%">
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelTPlate8", Model.LabelTPlate8 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td>呈<br />蛇</td>
                                    <td style="font-weight:bold;"><div>生</div>
                                        @Html.Label("LabelEightDoor8", Model.LabelEightDoor8 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td>天<br />任</td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelDPlate8", Model.LabelDPlate8 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>八</td>
                                    <td></td>
                                </tr>
                            </table>
                        </td>
                        <!-------------------- 一 -------------------->
                        <td style="border-color: black; text-align: center;">
                            <table style="width:100%">
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelTPlate1", Model.LabelTPlate1 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td>直<br />符</td>
                                    <td style="font-weight:bold;"><div>休</div>
                                        @Html.Label("LabelEightDoor1", Model.LabelEightDoor1 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td>天<br />蓬</td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelDPlate1", Model.LabelDPlate1 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>一</td>
                                    <td></td>
                                </tr>
                            </table>
                        </td>
                        <!-------------------- 六 -------------------->
                        <td style="border-color: black; text-align: center;">
                            <table style="width:100%">
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelTPlate6", Model.LabelTPlate6 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td>九<br />天</td>
                                    <td style="font-weight:bold;"><div>開</div>
                                        @Html.Label("LabelEightDoor6", Model.LabelEightDoor6 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td>天<br />心</td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>
                                        @Html.Label("LabelDPlate6", Model.LabelDPlate6 ?? string.Empty, new { @class = "control-label", @style = "font-weight: normal;" })
                                    </td>
                                    <td></td>
                                </tr>
                                <tr>
                                    <td></td>
                                    <td>六</td>
                                    <td></td>
                                </tr>
                            </table>
                        </td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                    </tr>
                    <tr>
                        <td style="border-color: black; text-align: center;">
                        </td>
                        <td style="border-color: black; text-align: center;">東北方</td>
                        <td style="border-color: black; text-align: center;">北方</td>
                        <td style="border-color: black; text-align: center;">西北方</td>
                        <td style="border-color: black; text-align: center;">
                        </td>
                    </tr>
                </table>
            </div>
        </div>
    </div>
}
@Html.Raw(ViewBag.message2)
