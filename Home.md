
/// 生成单号
/// 仓库所在国家Code+单号编码+日期+当天单号数量(四位编码)
public async Task CodeGenerateAsync(string prefix, string country, string dateFormat = "yyyyMMdd")
{
ArgumentNullException.ThrowIfNull(prefix);
ArgumentNullException.ThrowIfNull(dateFormat);
var thisday = DateTime.Now;
var dayStr = thisday.ToString(dateFormat);
string _rkportKey = $"WarehouseForm:Code:{prefix}:{dayStr}:{prefix}";
bool iskey = _cacheManger.IsSet(_rkportKey);
long rksort = await _cacheManger.IncrByAsync(_rkportKey);
if (!iskey)
{
await _cacheManger.ExpireAsync(_rkportKey, new TimeSpan(1, 0, 0, 0));
}
string suffix = rksort.ToString().PadLeft(4, '0');
return $"{country}{prefix}{dayStr}{suffix}";
}