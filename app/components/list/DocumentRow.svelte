<script lang="ts">
    import { Utils } from '@akylas/nativescript';
    import dayjs from 'dayjs';
    import CardChip from '~/components/common/CardChip.svelte';
    import CardIcon from '~/components/common/CardIcon.svelte';
    import RotableImageView from '~/components/common/RotableImageView.svelte';
    import DocumentSyncChip from '~/components/list/DocumentSyncChip.svelte';
    import GroupedRow from '~/components/list/GroupedRow.svelte';
    import { Item } from '~/components/list/MainList.svelte';
    import { createEventDispatcher } from 'svelte';
    import { lc } from '~/helpers/locale';
    import { appIcon } from '~/utils/appIcons';
    import { isAutoName } from '~/utils/documentCell';
    import { computeStorageSizes } from '~/utils/originals';
    import { formatStorageSizes } from '~/utils/ui';
    import type { Readable } from 'svelte/store';
    import { colors } from '~/variables';

    const dispatch = createEventDispatcher();

    export let item: Item;
    export let height: number;
    export let selectionMode: Readable<boolean>;
    export let syncEnabled: boolean;
    export let syncColors: string[];
    export let showDelete = false;

    $: ({ colorError, colorErrorContainer, colorOnSurface, colorOnSurfaceVariant, colorPrimary } = $colors);

    $: created = dayjs(item.doc.createdDate);
    $: title = isAutoName(item.doc.name) ? created.format('L LT') : item.doc.name;
    $: details = created.format('ll') + ' · ' + formatStorageSizes(computeStorageSizes(item.doc.pages));
</script>

<GroupedRow dividerInset={76} {height} {item} {selectionMode} {...$$restProps} on:tap on:longPress>
    <RotableImageView
        id="imageView"
        borderRadius={12}
        decodeWidth={Utils.layout.toDevicePixels(56)}
        document={item.doc}
        fadeDuration={100}
        height={70}
        item={item.doc.pages[0]}
        sharedTransitionTag="document_{item.doc.id}_{item.doc.pages[0]?.id}"
        stretch="aspectFill"
        verticalAlignment="center"
        width={56} />
    <stacklayout col={1} margin="0 12" verticalAlignment="center">
        <label color={colorOnSurface} fontSize={18} fontWeight="700" lineBreak="end" maxLines={1} text={title} />
        <label color={colorOnSurfaceVariant} fontSize={15} lineBreak="end" maxLines={1} marginTop={2} text={details} />
        <wraplayout marginTop={5} orientation="horizontal">
            <CardChip icon={appIcon('pages')} marginRight={6} text={item.doc.pages.length + ''} visibility={item.doc.pages.length > 1 ? 'visible' : 'collapsed'} />
            <DocumentSyncChip max={6} {syncColors} visibility={syncEnabled ? 'visible' : 'collapsed'} />
        </wraplayout>
    </stacklayout>
    <stacklayout col={2} orientation="horizontal" verticalAlignment="center">
        <CardIcon color={colorPrimary} marginRight={8} size={20} src={appIcon('favorite_on')} verticalAlignment="center" visibility={item.doc.favorite === 1 ? 'visible' : 'collapsed'} />
        {#if showDelete}
            <gridlayout
                backgroundColor={colorErrorContainer}
                borderRadius={22}
                columns="auto,auto"
                height={44}
                marginRight={4}
                padding="0 14"
                verticalAlignment="center"
                on:tap={() => dispatch('delete', item)}>
                <label class="mdi" color={colorError} fontSize={20} text="mdi-trash-can-outline" verticalAlignment="center" />
                <label col={1} color={colorError} fontSize={15} fontWeight="700" marginLeft={6} text={lc('delete')} verticalAlignment="center" />
            </gridlayout>
        {/if}
    </stacklayout>
</GroupedRow>
