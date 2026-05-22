from building import *
import rtconfig

cwd = GetCurrentDir()

src = ['./Source/system_MM32L3xx.c']
src += Glob('./HAL_lib/src/*.c')

CPPPATH = [
    cwd + '/../mm32l3xx-cmsis-latest/CMSIS/KEIL_CORE',
    cwd + '/Include',
    cwd + '/Source',
    cwd + '/HAL_lib/inc',
]

CPPDEFINES = ['USE_STDPERIPH_DRIVER']

if rtconfig.PLATFORM in ['gcc']:
    pass
elif rtconfig.PLATFORM in ['armcc', 'armclang']:
    src += ['./Source/KEIL_StartAsm/startup_MM32L3xx.s']
elif rtconfig.PLATFORM in ['iccarm']:
    src += ['./Source/IAR_StartAsm/startup_MM32L3xx.s']

group = DefineGroup('Libraries', src, depend = ['PKG_USING_MM32L3XX_HAL_DRIVER'], CPPPATH = CPPPATH, CPPDEFINES = CPPDEFINES)

Return('group')
