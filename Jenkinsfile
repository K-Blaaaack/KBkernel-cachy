// KBkernel 变体流水线：分支名决定变体（kbkernel-generic → generic）
@Library('kbkernel-ci') _

def variant = env.BRANCH_NAME?.replaceFirst(/^kbkernel-/, '') ?: 'generic'

properties([
  parameters([
    booleanParam(
      name: 'DRY_RUN',
      defaultValue: false,
      description: '只拉代码和跑检查，不真正编译。用来调试流水线本身；日常构建不要勾。'
    ),
    string(
      name: 'JOBS',
      defaultValue: '40',
      description: '编译时并行开多少线程。机器内存吃紧、出现 Killed 时改小（比如 8）。'
    )
  ])
])

echo "本次构建：分支 ${env.BRANCH_NAME} → 变体 ${variant}"

kbkernelBuild(
  variant:  variant,
  image:    'kbkernel-cachy-kbuild:latest',
  jobs:     (params.JOBS ?: '40') as Integer,
  timeoutM: 300,
  dryRun:   params.DRY_RUN == true,
  publish:  'gh-release'
)
