1. Table/StandardTable, 传入data并不是data!而是要传入一个对象，包括list(真正的装数据的数组), 以及pagination(对象, 包括total, pageSize, current三个属性, 推荐放state里)
2. Pro BasicTable, 如果List组件外层没有className为styles.standardList的组件的话, 样式会乱, 列表中横向显示会变为纵向显示
3. Pro 权限控制的关键代码在src/router.js 如果AuthorizedRoute组件的authority属性数组中没有当前角色，则无法跳转到主界面；权限设置在utils/authority.js的setAuthority函数
4. Pro common/menu的每个元素的authority属性可以是字符串，也可以是字符串数组
