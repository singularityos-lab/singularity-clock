project('singularity-clock', 'c',
  version: '0.1.0',
  meson_version: '>= 0.59.0'
)

i18n = import('i18n')
add_project_arguments('-DGETTEXT_PACKAGE="singularity-clock"', language: 'c')
subdir('po')

foundation_binary = get_option('foundation_binary')

if get_option('legacy_vala')
  add_languages('vala', native: false)

  gnome = import('gnome')

  gtk_dep            = dependency('sit-1')

  gee_dep            = dependency('gee-0.8')

  libsingularity_dep = dependency('singularity-1.0',
    fallback: ['libsingularity', 'libsingularity_dep']
  )

  if not meson.is_subproject() and libsingularity_dep.type_name() == 'internal'
    libsingularity_vapi_dir = join_paths(meson.project_build_root(), 'subprojects', 'libsingularity')
    add_project_arguments(['--vapidir=' + libsingularity_vapi_dir], language: 'vala')
  endif

  subdir('ui')

  resources = gnome.compile_resources(
    'singularity-clock-resources',
    'resources/dev.sinty.clock.gresource.xml',
    source_dir: [meson.current_source_dir(), meson.current_build_dir()],
    dependencies: main_ui
  )

  executable('singularity-clock',
    [
      'legacy/src/main.vala',
      'legacy/src/window.vala',
      'legacy/src/alarm.vala',
      'legacy/src/alarm_store.vala',
      'legacy/src/ringer.vala',
      'legacy/src/timers.vala',
      'legacy/src/timer_text.vala',
      'legacy/src/timer_service.vala',
      'legacy/src/alarms_view.vala',
      'legacy/src/world_view.vala',
      'legacy/src/agent_intents.vala',
      'legacy/src/stopwatch_view.vala',
      'legacy/src/timer_view.vala',
      'legacy/src/dock_status.vala',
      resources,
    ],
    dependencies: [gtk_dep, gee_dep, libsingularity_dep],
    install: true
  )

  alarm_test = executable('alarm-test',
    ['legacy/tests/alarm_test.vala', 'legacy/src/alarm.vala'],
    dependencies: [gtk_dep, gee_dep],
  )

  test('alarm', alarm_test)

  timers_test = executable('timers-test',
    ['legacy/tests/timers_test.vala', 'legacy/src/timer_text.vala'],
    dependencies: [dependency('glib-2.0'), dependency('gobject-2.0')],
  )

  test('timers', timers_test)

  shared_module('singularity-clock-widget',
    files('legacy/widget/world_widget.vala', 'legacy/src/alarm.vala'),
    dependencies: [gtk_dep, gee_dep, libsingularity_dep],
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
elif foundation_binary == ''
  foundationc = find_program('foundationc')
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'singularity-clock', check: true)
  custom_target('singularity-clock',
    output: 'singularity-clock',
    command: [foundationc, 'build', meson.current_source_dir() / 'singularity-clock',
              '--backend', 'llvm', '-o', '@OUTPUT@'],
    build_always_stale: true,
    build_by_default: true,
    install: true,
    install_dir: get_option('bindir')
  )
else
  install_data(foundation_binary,
    rename: 'singularity-clock',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('bindir')
  )
endif

foundation_widget = get_option('foundation_widget')

if not get_option('legacy_vala') and foundation_widget == ''
  run_command('foundation', 'package', 'prepare', meson.current_source_dir() / 'widget', check: true)
  widget_bundle = custom_target('widget-bundle',
    output: 'widget-bundle',
    command: [find_program('foundationc'), 'build-library', meson.current_source_dir() / 'widget',
              '--backend', 'llvm', '--kind', 'shared', '-o', '@OUTPUT@'],
    build_always_stale: true
  )
  custom_target('widget-module',
    input: widget_bundle,
    output: 'libsingularity-clock-widget.so',
    command: ['cp', '@INPUT@' / 'lib' / 'libsingularity_clock_widget.so', '@OUTPUT@'],
    build_by_default: true,
    install: true,
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
elif not get_option('legacy_vala')
  install_data(foundation_widget,
    rename: 'libsingularity-clock-widget.so',
    install_mode: 'rwxr-xr-x',
    install_dir: get_option('libdir') / 'singularity' / 'widgets'
  )
endif

install_data('widget/dev.sinty.clock.world.widget',
  install_dir: get_option('datadir') / 'singularity' / 'widgets'
)

service_conf = configuration_data()

service_conf.set('bindir', get_option('prefix') / get_option('bindir'))

configure_file(
  input: 'data/dev.sinty.clock.service.in',
  output: 'dev.sinty.clock.service',
  configuration: service_conf,
  install: true,
  install_dir: get_option('datadir') / 'dbus-1' / 'services'
)

install_data('data/dev.sinty.clock.desktop',
  install_dir: get_option('datadir') / 'applications'
)

install_data('data/dev.sinty.clock.gschema.xml',
  install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

install_data('data/dev.sinty.clock.json',
  install_dir: get_option('datadir') / 'singularity' / 'app-settings'
)

install_data('data/icons/dev.sinty.clock.svg',
  install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

iride = find_program('iride', required: get_option('iride'))

if iride.found()
  custom_target('iride-icon',
    input: 'data/icons/iride/iride.json',
    output: 'dev.sinty.clock.iride',
    depend_files: files(
      'data/icons/iride/layers/000.svg',
      'data/icons/iride/layers/001.svg',
      'data/icons/iride/layers/002.svg',
      'data/icons/iride/layers/003.svg',
      'data/icons/iride/layers/004.svg',
      'data/icons/iride/layers/005.svg',
      'data/icons/iride/layers/006.svg',
      'data/icons/iride/layers/007.svg',
      'data/icons/iride/layers/008.svg',
      'data/icons/iride/layers/009.svg',
      'data/icons/iride/layers/010.svg',
      'data/icons/iride/layers/011.svg',
      'data/icons/iride/layers/012.svg',
      'data/icons/iride/layers/013.svg',
      'data/icons/iride/layers/014.svg',
      'data/icons/iride/layers/015.svg',
      'data/icons/iride/layers/016.svg',
      'data/icons/iride/layers/017.svg',
      'data/icons/iride/layers/018.svg',
      'data/icons/iride/layers/019.svg',
      'data/icons/iride/layers/020.svg',
      'data/icons/iride/layers/021.svg',
      'data/icons/iride/layers/022.svg',
      'data/icons/iride/layers/023.svg',
      'data/icons/iride/layers/024.svg',
      'data/icons/iride/layers/025.svg',
      'data/icons/iride/layers/026.svg',
    ),
    command: [iride, 'build', meson.current_source_dir() / 'data' / 'icons' / 'iride', '@OUTPUT@'],
    install: true,
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
  )
endif

install_subdir('guide/C',
  install_dir: get_option('datadir') / 'singularity' / 'help'
)
