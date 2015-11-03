支持移动端上传，基于jquery，使用范例：
 * $('.add_photo_btn').Mobile_upload({
 *      multiple:true, //多图上传
 *      ajax:{
 *          url:st.cfg.upload,   //ajax上传的接口地址
 *          loading:this.$el.find('.loading')  //相关的loading显示
 *      },
 *      max:9, //最大单次选中文件
 *      maxFileSize:9*1024*1024,  //最大文件尺寸
 *      callback:function(result,name,postName){  //上传成功后的回调
 *      }
 *  });