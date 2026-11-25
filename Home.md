[
  {
    "label": "任务描述",
    "label_zh": "任务描述",
    "label_en": "Description",
    "field": "todo_desc",
    "regexp": "/^.{1,256}$/",
    "replace": true,
    "position": ["collection"],
    "groupKey": "基础属性"
  },
  {
    "label": "业务子类",
    "label_zh": "业务子类",
    "label_en": "Sub Business Type",
    "field": "sub_category_name",
    "options": [
      {
        "item_id": "Perocess_Type_CBCCrmRepOfficePoolReReport",
        "dict_id": "Perocess_Type",
        "enum_field_value": "CBCCrmRepOfficePoolReReport",
        "value_label_zh": "公海池打捞申请",
        "value_label_en": "High Seas Pool Salvage Application",
        "order_num": 5,
        "status": 0,
        "has_child": 0,
        "parent_item_id": "Task_Category_Customer",
        "description_zh": null,
        "description_en": null,
        "owner": null,
        "parentValue": "Customer",
        "id": "CBCCrmRepOfficePoolReReport",
        "label": "公海池打捞申请"
      },
      {
        "item_id": "Perocess_Type_crossWebsiteReport",
        "dict_id": "Perocess_Type",
        "enum_field_value": "crossWebsiteReport",
        "value_label_zh": "跨站报备",
        "value_label_en": "Cross-site registration",
        "order_num": 6,
        "status": 0,
        "has_child": 0,
        "parent_item_id": "Task_Category_Customer",
        "description_zh": null,
        "description_en": null,
        "owner": null,
        "parentValue": "Customer",
        "id": "crossWebsiteReport",
        "label": "跨站报备"
      },
      {
        "item_id": "Perocess_Type_PotentialNATransferToBD",
        "dict_id": "Perocess_Type",
        "enum_field_value": "PotentialNATransferToBD",
        "value_label_zh": "NA客户流转BD申请",
        "value_label_en": "NA Customer Transfer BD Application",
        "order_num": 6,
        "status": 0,
        "has_child": 0,
        "parent_item_id": "Task_Category_Customer",
        "description_zh": null,
        "description_en": null,
        "owner": null,
        "parentValue": "Customer",
        "id": "PotentialNATransferToBD",
        "label": "NA客户流转BD申请"
      },
     
    ],
    "type": "checkbox",
    "mergeTag": true,
    "position": ["collection"],
    "groupKey": "基础属性",
    "parentField": "category_name"
  },
  {
    "label": "状态",
    "label_zh": "状态",
    "label_en": "Status",
    "field": "todo_status_name",
    "options": [
      {
        "id": 0,
        "label": "处理中"
      },
      {
        "id": 1,
        "label": "已完成"
      }
    ],
    "type": "checkbox",
    "mergeTag": true,
    "position": ["collection"],
    "groupKey": "基础属性"
  },
  {
    "label": "责任人",
    "label_zh": "责任人",
    "label_en": "Owner",
    "field": "handler_name",
    "type": "custom",
    "slotName": "autocomplete",
    "replace": true,
    "position": ["collection"],
    "groupKey": "基础属性"
  },
  {
    "label": "站点",
    "label_zh": "站点",
    "label_en": "Site",
    "field": "site_name",
    "options": [
      {
        "item_id": "site_type-CN",
        "dict_id": "site_type",
        "enum_field_value": "cn",
        "value_label_zh": "中国站",
        "value_label_en": "China",
        "order_num": 1,
        "status": 0,
        "has_child": 0,
        "children": [],
        "parent_item_id": "",
        "description_zh": null,
        "description_en": null,
        "owner": "",
        "parent_value_label_zh": null,
        "owner_domain_account": null,
        "owner_name": null,
        "parent_value_label_en": null,
        "parent_enum_field_value": null,
        "id": "cn",
        "label": "中国站"
      },
      {
        "item_id": "site_type-HK",
        "dict_id": "site_type",
        "enum_field_value": "hk",
        "value_label_zh": "国际站",
        "value_label_en": "International",
        "order_num": 2,
        "status": 0,
        "has_child": 0,
        "children": [],
        "parent_item_id": "",
        "description_zh": null,
        "description_en": null,
        "owner": "",
        "parent_value_label_zh": null,
        "owner_domain_account": null,
        "owner_name": null,
        "parent_value_label_en": null,
        "parent_enum_field_value": null,
        "id": "hk",
        "label": "国际站"
      },
      {
        "item_id": "site_type-EUR",
        "dict_id": "site_type",
        "enum_field_value": "eur",
        "value_label_zh": "欧洲站",
        "value_label_en": "Europe",
        "order_num": 3,
        "status": 0,
        "has_child": 0,
        "children": [],
        "parent_item_id": "",
        "description_zh": null,
        "description_en": null,
        "owner": "",
        "parent_value_label_zh": null,
        "owner_domain_account": null,
        "owner_name": null,
        "parent_value_label_en": null,
        "parent_enum_field_value": null,
        "id": "eur",
        "label": "欧洲站"
      }
    ],
    "type": "radio",
    "replace": true,
    "position": ["collection"],
    "groupKey": "基础属性"
  },
  {
    "label": "创建人",
    "label_zh": "创建人",
    "label_en": "Creator",
    "field": "applicant_name",
    "type": "custom",
    "slotName": "autocomplete",
    "replace": true,
    "groupKey": "基础属性"
  },
  {
    "label": "提交时间",
    "label_zh": "提交时间",
    "label_en": "Submitted At",
    "field": "application_time",
    "options": [
      {
        "id": "7",
        "label": " 最近七天"
      },
      {
        "id": "30",
        "label": " 最近一个月"
      },
      {
        "id": "90",
        "label": " 最近三个月"
      },
      {
        "id": "365",
        "label": " 最近一年"
      }
    ],
    "type": "radio",
    "replace": true,
    "groupKey": "基础属性"
  }
]
