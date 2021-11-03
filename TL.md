# TL implementation manual
Each TL is a dynamically loadable component that implements collectives primitives defined in common interface ucc_tl_iface_t (src/components/tl/ucc_tl.h)
TLs are discovered in runtime and used by CLs (higher level layers that build collective schedules using TL backends)

## Interface
TL interface can be split into groups: control and data.
```
typedef struct ucc_tl_iface {
    ucc_component_iface_t          super;
    ucs_config_global_list_entry_t tl_lib_config;
    ucs_config_global_list_entry_t tl_context_config;
    ucc_base_lib_iface_t           lib;
    ucc_base_context_iface_t       context;
    ucc_base_team_iface_t          team;
    ucc_base_coll_iface_t          coll;
    ucc_tl_service_coll_t          scoll;
    ucc_base_coll_alg_info_t *     alg_info[UCC_COLL_TYPE_NUM];
} ucc_tl_iface_t;
```
Control includes: ucc_base_lib_iface_t, ucc_base_context_iface_t, ucc_base_team_iface_t
* lib: tl library object constructor/destructor and get_lib_attr
* context: tl context object constructor/destructor and get_context_attr
* team: tl team constructor/destructor, team_create_test

Data includes: ucc_base_coll_iface_t
* coll: collective_init

## Code structure
