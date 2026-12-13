@Library('kbkernel-ci') _

properties([
  parameters([
    booleanParam(name: 'DRY_RUN', defaultValue: true,
                 description: '试运行：只做检出与门禁，不编译'),
    string(name: 'JOBS', defaultValue: '40', description: '并行度（OOM 时调小）')
  ])
])

kbkernelBuild(
  variant:  'generic',
  image:    'kbkernel-cachy-kbuild:latest',
  jobs:     (params.JOBS ?: '40') as Integer,
  timeoutM: 300,
  dryRun:   (params.DRY_RUN == null ? true : params.DRY_RUN)
)
