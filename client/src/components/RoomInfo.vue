<template>
  <div>
    <div v-if="settingsLoading" class="text-center">
      <v-progress-circular
        :size="70"
        :width="7"
        color="blue"
        indeterminate
      ></v-progress-circular>
    </div>
    <v-alert
      border="left"
      type="warning"
      v-else-if="!settings"
    >
      <p><strong>Sala não carregada!</strong></p>
      <p class="mb-0">Verifique sua conexão com a internet. Tente recriar a sala.</p>
    </v-alert>
    <template v-else>
      <div class="my-3 headline">Membros da sala</div>
      <v-row v-if="stats">
        <v-col class="text-center">
          <div class="mb-3">
            <v-progress-circular
              :rotate="270"
              :size="100"
              :width="15"
              :value="settings.max_connections == 0 ? 100 : ((stats.connections / settings.max_connections) * 100)"
              color="blue"
            >
              {{ stats.connections }} <template v-if="settings.max_connections > 0">/ {{ settings.max_connections }}</template>
            </v-progress-circular>
          </div>
        </v-col>
        <v-col>
          <v-simple-table>
            <template v-slot:default>
              <thead>
                <tr>
                  <th> Nome exibido </th>
                  <th class="text-center"> É host </th>
                  <th class="text-center"> É admin </th>
                  <th class="text-center"> Está mudo </th>
                </tr>
              </thead>
              <tbody v-if="stats.members.length > 0">
                <tr v-for="member in stats.members" :key="member.id">
                  <td>{{ member.displayname }}</td>
                  <td class="text-center">
                    <v-icon v-if="stats.host == member.id" small color="green">mdi-keyboard</v-icon>
                    <v-icon v-else small color="red">mdi-keyboard</v-icon>
                  </td>
                  <td class="text-center">
                    <v-icon v-if="member.admin" small color="green">mdi-shield-check</v-icon>
                    <v-icon v-else small color="red">mdi-shield-off</v-icon>
                  </td>
                  <td class="text-center">
                    <v-icon v-if="member.muted" small color="red">mdi-volume-mute</v-icon>
                    <v-icon v-else small color="green">mdi-volume-high</v-icon>
                  </td>
                </tr>
              </tbody>
              <tbody v-else>
                <tr>
                  <td style="pointer-events: none;" colspan="4" class="text-center">nenhum membro</td>
                </tr>
              </tbody>
            </template>
          </v-simple-table>
        </v-col>
      </v-row>

      <template v-if="statsErr && room.running">
        <v-alert
          border="left"
          type="info"
          v-if="room.status.includes('starting')"
        >
          <p><strong>Estatísticas da sala não estão disponíveis.</strong></p>
          <p class="mb-0">Porque a sala está iniciando. Elas estarão disponíveis em breve.</p>
        </v-alert>
        <v-alert
          border="left"
          type="warning"
          v-else
        >
          <p><strong>Estatísticas da sala não estão disponíveis.</strong></p>
          <p class="mb-0">{{ statsErr }}</p>
        </v-alert>
      </template>

      <div class="text-center mt-3">
        <v-btn @click="LoadStats" :loading="statsLoading" :disabled="!room.running">Recarregar</v-btn>
      </div>

      <div class="my-3 headline">Configurações principais</div>
      <v-simple-table>
        <template v-slot:default>
          <tbody>
            <tr><th style="width:50%;"> Nome </th><td>{{ settings.name }}</td></tr>
            <tr><th> Imagem Neko </th><td>{{ settings.neko_image }}</td></tr>
            <tr><th> Senha do usuário </th><td>
              <RoomLink :roomId="roomId" :password="settings.user_pass" label="link de convite para usuários" />
            </td></tr>
            <tr><th> Senha do admin </th><td>
              <RoomLink :roomId="roomId" :password="settings.admin_pass" label="link de convite para admins" />
            </td></tr>
            <tr v-if="!usesMux"><th> Conexões máximas </th><td>
              <template v-if="settings.max_connections > 0">{{ settings.max_connections }}</template>
              <i v-else>ilimitado porque usa mux</i>
            </td></tr>
            <tr><th> Proteção de controle </th><td>{{ settings.control_protection }}</td></tr>
            <tr><th> Controle implícito </th><td>{{ settings.implicit_control }}</td></tr>
          </tbody>
        </template>
      </v-simple-table>

      <div class="my-3 headline">Configurações de vídeo</div>
      <v-simple-table>
        <template v-slot:default>
          <tbody>
            <tr><th style="width:50%;"> Tela </th><td>{{ settings.screen }}</td></tr>
            <tr><th> Codec de vídeo </th><td>{{ settings.video_codec }}</td></tr>
            <tr><th> Taxa de bits do vídeo </th><td>{{ settings.video_bitrate }}</td></tr>
            <tr><th> Pipeline de vídeo </th><td>{{ settings.video_pipeline }}</td></tr>
            <tr><th> FPS máximo </th><td>{{ settings.video_max_fps }}</td></tr>
          </tbody>
        </template>
      </v-simple-table>

      <div class="my-3 headline">Configurações de áudio</div>
      <v-simple-table>
        <template v-slot:default>
          <tbody>
            <tr><th style="width:50%;"> Codec de áudio </th><td>{{ settings.audio_codec }}</td></tr>
            <tr><th> Taxa de bits do áudio </th><td>{{ settings.audio_bitrate }}</td></tr>
            <tr><th> Pipeline de áudio </th><td>{{ settings.audio_pipeline }}</td></tr>
          </tbody>
        </template>
      </v-simple-table>

      <div class="my-3 headline">Configurações de transmissão</div>
      <v-simple-table>
        <template v-slot:default>
          <tbody>
            <tr><th style="width:50%;"> Pipeline de transmissão </th><td>{{ settings.broadcast_pipeline }}</td></tr>
          </tbody>
        </template>
      </v-simple-table>

      <div class="my-3 headline">Variáveis de ambiente</div>
      <v-simple-table>
        <template v-slot:default>
          <tbody>
            <tr v-for="(val, key) in settings.envs" :key="key"><th style="width:50%;">{{ key }}</th><td>{{ val }}</td></tr>
          </tbody>
        </template>
      </v-simple-table>

      <template v-if="settings.labels && Object.keys(settings.labels).length > 0">
        <div class="my-3 headline">Rótulos</div>
        <v-simple-table>
          <template v-slot:default>
            <tbody>
              <tr v-for="(val, key) in settings.labels" :key="key"><th style="width:50%;">{{ key }}</th><td>{{ val }}</td></tr>
            </tbody>
          </template>
        </v-simple-table>
      </template>

      <template v-if="settings.mounts && settings.mounts.length > 0">
        <div class="my-3 headline">Montagens</div>
        <v-simple-table>
          <template v-slot:default>
            <tbody>
              <tr v-for="({ type, host_path, container_path }, index) in settings.mounts" :key="index"><td style="width:50%;">{{ host_path }} <v-chip small>{{ type }}</v-chip></td><td>{{ container_path }}</td></tr>
            </tbody>
          </template>
        </v-simple-table>
      </template>

      <div class="my-3 headline">Recursos</div>
      <v-simple-table>
        <template v-slot:default>
          <tbody>
            <tr><th style="width:50%;"> CPUs </th><td :title="settings.resources.nano_cpus"><span v-if="settings.resources.nano_cpus">{{ settings.resources.nano_cpus | nanocpus }}</span><i v-else>--não definido--</i></td></tr>
            <tr><th> Memória </th><td :title="settings.resources.memory"><span v-if="settings.resources.memory">{{ settings.resources.memory | memory }}</span><i v-else>--não definido--</i></td></tr>
            <tr><th> Participação de CPU </th><td :title="settings.resources.cpu_shares"><span v-if="settings.resources.cpu_shares">{{ settings.resources.cpu_shares }}</span><i v-else>--não definido--</i></td></tr>
            <tr><th> Memória compartilhada </th><td :title="settings.resources.shm_size">{{ settings.resources.shm_size | memory }}</td></tr>
            <tr><th> GPUs </th><td><span v-if="settings.resources.gpus && settings.resources.gpus.length > 0">{{ settings.resources.gpus.join(",") }}</span><i v-else>--não usado--</i></td></tr>
            <tr><th> Dispositivos </th><td><span v-if="settings.resources.devices && settings.resources.devices.length > 0">{{ settings.resources.devices.join(",") }}</span><i v-else>--nenhum--</i></td></tr>
          </tbody>
        </template>
      </v-simple-table>

      <div class="my-3 headline">Rede</div>
      <v-simple-table>
        <template v-slot:default>
          <tbody>
            <tr><th style="width:50%;"> Nome do host </th><td>{{ settings.hostname }}</td></tr>
            <tr><th> DNS </th><td><span v-if="settings.dns">{{ settings.dns.join(", ") }}</span><i v-else>--padrão do sistema--</i></td></tr>
          </tbody>
        </template>
      </v-simple-table>

      <div class="my-3 headline">Política do navegador</div>
      <v-simple-table v-if="settings.browser_policy">
        <template v-slot:default>
          <tbody>
            <tr><th> Tipo </th><td>{{ settings.browser_policy.type }}</td></tr>
            <tr><th> Caminho </th><td>{{ settings.browser_policy.path }}</td></tr>
            <tr><th> Conteúdo </th><td>
              <v-simple-table>
                <template v-slot:default>
                  <tbody>
                    <tr><th> Extensões </th><td>{{ BrowserExtensions(settings.browser_policy.content.extensions).join(', ') }}</td></tr>
                    <tr><th> Ferramentas de desenvolvedor </th><td>{{ settings.browser_policy.content.developer_tools }}</td></tr>
                    <tr><th> Dados persistentes </th><td>{{ settings.browser_policy.content.persistent_data }}</td></tr>
                  </tbody>
                </template>
              </v-simple-table>
            </td></tr>
          </tbody>
        </template>
      </v-simple-table>
      <div v-else> nenhum </div>
    </template>
  </div>
</template>

<script lang="ts">
import { Vue, Component, Prop, Watch } from 'vue-property-decorator'
import { AxiosError } from 'axios'
import RoomLink from './RoomLink.vue'

import {
  RoomStats,
  RoomMember,
  RoomSettings,
  RoomEntry,
} from '@/api/index'

@Component({
  components: {
    RoomLink,
  }
})
export default class RoomInfo extends Vue {
  @Prop(String) readonly roomId!: string

  public statsLoading = false
  public statsErr = ""
  public stats: RoomStats | null = null

  public settingsLoading = false
  public settings: RoomSettings | null = null

  get room(): RoomEntry {
    return this.$store.state.rooms.find(({ id }: RoomEntry) => id == this.roomId)
  }

  @Watch('roomId', { immediate: true })
  async SetRoomId(roomId: string) {
    this.stats = null
    this.statsErr = ""
    this.settings = null
    this.settingsLoading = true

    try {
      this.settings = await this.$store.dispatch('ROOMS_SETTINGS', roomId)
      if (this.room.running) {
        this.LoadStats()
      }
    } catch(e) {
      const response = (e as AxiosError).response
      if (response) {
        this.$swal({
          title: 'Server error',
          text: String(response.data),
          icon: 'error',
        })
      } else {
        this.$swal({
          title: 'Network error',
          text: String(e),
          icon: 'error',
        })
      }
    } finally {
      this.settingsLoading = false
    }
  }

  @Watch('room.status')
  async LoadStats() {
    this.statsLoading = true

    try {
      const stats = await this.$store.dispatch('ROOMS_STATS', this.roomId)
      stats.members.sort(function(a: RoomMember, b: RoomMember) {
        const nameA = a.displayname?.toUpperCase() || "";
        const nameB = b.displayname?.toUpperCase() || "";

        if (nameA < nameB) {
          return -1
        }

        if (nameA > nameB) {
          return 1
        }

        return 0
      })
      this.stats = stats
      this.statsErr = ""
    } catch(e) {
      const response = (e as AxiosError).response
      if (response) {
        this.statsErr = `Server error: ${response.data}`
      } else {
        this.statsErr = `Network error: ${String(e)}`
      }
    } finally {
      this.statsLoading = false
    }
  }

  get usesMux() {
    return this.$store.state.roomsConfig.uses_mux
  }

  get allBrowserExtensions() {
    if (!this.settings?.browser_policy?.type) return {}

    /*return this.$store.state.browserPolicyExtensions.map(({ text, value }: {
        text: string;
        value: Record<BrowserPolicyTypeEnum, BrowserPolicyExtension>;
      }) => [value[this.settings.browser_policy.type], text])*/

    const obj = {} as Record<string, string>
    for (const { value, text } of this.$store.state.browserPolicyExtensions) {
      const id = value[this.settings.browser_policy.type].id
      obj[id] = text
    }

    return obj
  }

  BrowserExtensions(extensions: { id: string }[]) {
    return extensions.map(({ id }: { id: string }) =>
      id in this.allBrowserExtensions ? this.allBrowserExtensions[id] : id)
  }
}
</script>

