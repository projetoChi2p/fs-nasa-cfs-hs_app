project(CFS_HS C)

set(APP_SRC_FILES
  fsw/src/hs_app_monitor.c
  fsw/src/hs_event_monitor.c
  fsw/src/hs_exec_monitor.c
  fsw/src/hs_msg_action.c
  fsw/src/hs_sysmon.c
  fsw/src/hs_app.c
  fsw/src/hs_cmds.c
)

if (CFE_EDS_ENABLED)
  list(APPEND APP_SRC_FILES
    fsw/src/hs_eds_dispatch.c
  )
else()
  list(APPEND APP_SRC_FILES
    fsw/src/hs_dispatch.c
  )
endif()

# Static tables (mission toolchain option HS_APP_USE_STATIC_TABLE): the table sources are
# compiled into the app instead of being built as .tbl files. The mission copy in
# <mission>_defs/tables/ is used when there is one, otherwise fsw/tables/.
if(HS_APP_USE_STATIC_TABLE)
  foreach(HS_TBL hs_amt hs_emt hs_mat hs_xct)
    cfe_locate_implementation_file(HS_TBL_SRC_${HS_TBL} "${HS_TBL}.c"
      FALLBACK_FILE "${CMAKE_CURRENT_SOURCE_DIR}/fsw/tables/${HS_TBL}.c"
      SUBDIR tables
    )
    list(APPEND APP_SRC_FILES ${HS_TBL_SRC_${HS_TBL}})
  endforeach()
  add_definitions(-DHS_APP_USE_STATIC_TABLE=1)
endif()

# Create the app module
add_cfe_app(hs_app ${APP_SRC_FILES})

# This permits direct access to public headers in the fsw/inc directory
target_include_directories(hs_app PUBLIC fsw/inc)
add_cfe_app_dependency(hs_app iodriver)

set(APP_TABLE_FILES
  fsw/tables/hs_mat.c
  fsw/tables/hs_xct.c
  fsw/tables/hs_amt.c
  fsw/tables/hs_emt.c
)

if(NOT HS_APP_USE_STATIC_TABLE)
  add_cfe_tables(hs ${APP_TABLE_FILES})
endif()

# If UT is enabled, then add the tests from the subdirectory
# Note that this is an app, and therefore does not provide
# stub functions, as other entities would not typically make
# direct function calls into this application.
if(ENABLE_UNIT_TESTS)
  add_subdirectory(unit-test)
endif()
