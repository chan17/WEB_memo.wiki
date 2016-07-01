var arr = ['a', 'b', 'c', '1', 0, 'c', 1, '', 1, 0];
var ret = [];
function unique(arr) {
  var hash = {};

  for (var i = 0; i < arr.length; i++) {
    var item = arr[i];
    var key = typeof(item) + item;
    console.log(key);
    if (hash[key] !== 1) {
      ret.push(item);
      hash[key] = 1;
    }
  }

  return ret;
}
unique(arr);
console.log(ret);