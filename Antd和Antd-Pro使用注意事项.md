1. Table/StandardTable, 传入data并不是data!而是要传入一个对象，包括list(真正的装数据的数组), 以及pagination(对象, 包括total, pageSize, current三个属性, 推荐放state里)
2. Pro BasicTable, 如果List组件外层没有className为styles.standardList的组件的话, 样式会乱, 列表中横向显示会变为纵向显示
