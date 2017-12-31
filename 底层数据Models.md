## 总体说明

底层数据存储使用realm。API可参见<https://realm.io/docs/javascript/latest/>

### 一些公共字段说明：

- `id` 主键，使用uuid。
- `order` 顺序值，使用整型数字。
- `createdAt` 记录创建时间，`Date`对象。
- `updatedAt` 记录创建时间，`Date`对象。

### 链接和反向链接说明：

realm支持多个Schema之间的关联。关联关系分为正向关联和反向关联。

例如`Notebook`包含多个分类，则声明为`categories`属性，值为`Category`实例集合。

而`Category`中只需要声明一个反向链接属性，如`notebook`，则当`Notebook`的`categories`变更时，这个`notebook`属性会自动更新，不需要手工维护。


## Config

配置项，一个`key`对应一个`value`

```javascript
const ConfigSchema = {
	name: 'Config',
	primaryKey: 'key',
	properties: {
		key: 'string',
		value: 'string'
	}
};
```

## 笔记本

`categories`是`Category`实例集合，表示笔记本包含的分类。
`notes`是`Note`实例集合，表示笔记本包含的笔记。

```javascript
const NotebookSchema = {
	name: 'Notebook',
	primaryKey: 'id',
	properties: {
		id: 'string',
		title: 'string',
		order: 'int',
		createdAt: 'date',
		updatedAt: 'date',
		categories: 'Category[]',
		notes: 'Note[]'
	}
};
```

## 分类

`notebook`是`Category`所属的笔记本，为反向链接。
`notes`是`Note`实例集合，表示笔记本包含的笔记。

```javascript
const CategorySchema = {
	name: 'Category',
	primaryKey: 'id',
	properties: {
		id: 'string',
		title: 'string',
		order: 'int',
		createdAt: 'date',
		updatedAt: 'date',
		notes: 'Note[]',
		notebook: {
			type: 'linkingObjects',
			objectType: 'Notebook',
			property: 'categories'
		}
	}
};
```

## 笔记

```javascript
const NoteSchema = {
	name: 'Note',
	primaryKey: 'id',
	properties: {
		id: 'string',
		title: 'string',
		content: 'string',
		order: 'int',
		createdAt: 'date',
		updatedAt: 'date',
		localVersion: 'int',
		remoteVersion: 'int',
		attachments: 'Attachment[]',
		versions: {
			type: 'linkingObjects',
			objectType: 'Version',
			property: 'notes'
		},
		category: {
			type: 'linkingObjects',
			objectType: 'Category',
			property: 'notes'
		},
		notebook: {
			type: 'linkingObjects',
			objectType: 'Notebook',
			property: 'notes'
		}
	}
};
```

## 附件

`note`是附件所属笔记，为反向关联。

```javascript
const AttachmentSchema = {
	name: 'Attachment',
	primaryKey: 'id',
	properties: {
		id: 'string',
		filename: 'string',
		ext: 'string',
		size: 'int',
		createdAt: 'date',
		updatedAt: 'date',
		localPath: 'string',
		remotePath: 'string',
		note: {
			type: 'linkingObjects',
			objectType: 'Note',
			property: 'attachments'
		}
	}
};
```

## 版本记录

记录历史版本，每一个版本可能包含多个笔记的变更

```javascript
const VersionSchema = {
	name: 'Version',
	primaryKey: 'id',
	properties: {
		id: 'string',
		message: 'string',
		createdAt: 'date',
		updatedAt: 'date',
		notes: 'Note[]'
	}
};
```

## 版本记录的笔记内容

通过笔记ID和版本ID联合查询，可以得到指定版本的笔记内容。

```javascript
const VersionNoteContentSchema = {
	name: 'VersionNoteContent',
	primaryKey: 'id',
	properties: {
		id: 'string',
		noteId: 'string',
		versionId: 'string',
		content: 'string',
		createdAt: 'date',
		updatedAt: 'date',
	}
};
```

## 任务

记录当前还没有完成的任务

```javascript
const TaskSchema = {
	name: 'Task',
	primaryKey: 'id',
	properties: {
		id: 'string',
		type: 'string',
		priority: 'int',
		targetId: 'string',
		data: 'string',
		status: 'int',
		createdAt: 'date',
		updatedAt: 'date',
		log: 'string[]',
	}
};
```